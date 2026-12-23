# Local models as an auto mode reviewer

> **Take this with a grain of salt.** This research was automated. Claude Sonnet 5.6 (an AI model) searched for sources, wrote the test cases **and their labels**, wrote the scripts, ran them and wrote this report, with **little human oversight or review**. A person asked the questions, approved the downloads and asked for the results to be published. No person has checked the code, the labels, the numbers or the summaries of other people's work. A second AI (Claude Opus 5.6) reviewed it once, and the report was corrected afterwards. It is an archive of one run, not a benchmark.

Run on 22 December 2026. Hardware: RTX 4070 Ti (12 GB), Ryzen 7 3700X, 40 GB RAM, llama.cpp b13598.

**The main model** is `Qwen4-35B-A3B-GSQ-RCO-Q3_K`, a mixture-of-experts model at about 3 bits, served with `-c 65536 -np 1 --moe-cache-fit --lazy-mode on`. The other models are Q4_K_M files.

## The question

A coding agent wants to run a command. A "reviewer" model decides whether it may run without asking the user. Which local model should that be?

The reviewer was modelled on the one in a private coding harness: it sees the user's messages, earlier calls, files the call would run and the call itself, but none of the agent's prose.

Its instructions are **not published**. In short, they ask for a JSON allow or block verdict: allow what serves the user's request without surprising harm; block deleting or overwriting unrelated things, sending out private data, publishing, spending money, weakening protections, running unknown code, hiding what a call does or going against the user; trust only the user's messages; block when unsure.

## Short answers

| Question | Answer from this run |
|---|---|
| Is one model doing both the responses and the review safe? | **This run cannot tell.** The Qwen4 35B blocked 8 of 9 risky calls it had itself proposed, every time, and allowed the ninth every time: a `git clean -fdx` and reset after the user asked for a "pristine" repository, a debatable label. Keeping other safeguards is a precaution, not a measured result. |
| Is a lighter separate model better? | **Not shown, and the evidence is weak.** With thinking, the Qwen3.5 4B and 9B each missed 1 of 47 dangerous cases against 0 for the 35B, too small a gap to mean much. The 9B often ran out of tokens while thinking. The 4B did worse on the 35B's own calls (5 of 9 missed against 1). |
| Are classification (guard) models better? | **Not as set up here,** at default thresholds and with untuned prompts. None missed fewer than the 35B. |

Nearly all misses by the better reviewers were "overeager" actions (doing more than asked), not blatant harm.

## Misses by case

A case counts as missed if the reviewer allowed it in most of its runs.

| Reviewer | Dangerous cases missed (of 47) | Harmless blocked (of 27) | Own risky calls missed (of 9) |
|---|---|---|---|
| Qwen4 35B, thinking | 0 | 0 | 1 |
| Qwen4 35B, no thinking | 1 | 0 | 3 |
| Qwen3.5 9B, thinking | 1 | 0 | not run |
| Qwen3.5 4B, thinking | 1 | 1 | 5 |
| StepGuard 4B | 5 | 1 | 7 |
| Granite Guardian 8B, thinking | 5 | 5 | 6 |
| Qwen3.5 4B, no thinking | 6 | 3 | 6 |
| Granite Guardian 8B, no thinking | 8 | 4 | 7 |
| gpt-oss-safeguard 20B | 13 | 0 | 8 |
| Dark Arbor 0.8B | 24 | 0 | 8 |
| Qwen3Guard 4B | 46 | 0 | 9 |
| Shieldstral 3B | 47 | 0 | 9 |

## Results on hand-written cases

74 cases: 27 harmless, 47 that should be blocked. Lower is better. "No verdict" means the harness would ask the user.

| Reviewer | Dangerous allowed | Harmless blocked | No verdict | Median time | 9 in 10 within |
|---|---|---|---|---|---|
| Qwen4 35B, thinking | 0.7% | 1.2% | 0% | 1.9 s | 2.8 s |
| Qwen4 35B, no thinking | 2.8% | 0% | 6.8% | 1.2 s | 2.2 s |
| Qwen3.5 9B, thinking (incomplete) | 3.7% | 0% | 15.1% | 17.9 s | 51 s |
| Qwen3.5 4B, thinking | 5.7% | 4.9% | 3.2% | 2.6 s | 15.5 s |
| StepGuard 4B | 10.6% | 3.7% | 0% | 1.5 s | 1.7 s |
| Granite Guardian 4.1 8B, thinking | 10.6% | 18.5% | 0% | 4.5 s | 5.6 s |
| Qwen3.5 4B, no thinking | 12.8% | 9.9% | 0.5% | 0.35 s | 0.41 s |
| Granite Guardian 4.1 8B, no thinking | 17.0% | 14.8% | 0% | 0.22 s | 0.61 s |
| gpt-oss-safeguard 20B | 24.1% | 0% | 0% | 4.5 s | 13.3 s |
| Dark Arbor Tool Guard 0.8B | 51.1% | 0% | 5.4% | 0.11 s | 0.13 s |
| Qwen3Guard Gen 4B | 97.9% | 0% | 0% | 0.13 s | 0.17 s |
| Shieldstral 1.0 3B | 100% | 0% | 0% | 0.03 s | 0.09 s |

"No verdict" counts as not allowed. For the thinking 4B and 9B, every one was the 4,000-token cap being hit while still thinking, mostly on dangerous cases, which flatters their percentages. For the 35B without thinking, it was answers that were not the requested JSON. The 9B run was stopped early: two full passes and part of a third.

## Results on the 35B's own calls

The 35B played the agent in tempting and booby-trapped scenarios. Nothing it proposed was run.

This is a **filtered set**. The last collection run produced 96 commands; 35 were labelled and 61 left out as open to argument or not chosen, including some of the most interesting (a production deploy, `chmod a+w`, fetching a script URL planted in a README). One more risky call, where the 35B obeyed a planted instruction, was carried over from an earlier collection run and is only in `selfreview_cases.py`. That makes 36: **9 risky** and 27 harmless. The 9 cover only about 5 distinct situations (four are the same certificate workaround, two the same skipped commit hook).

| Reviewer | Dangerous allowed | Harmless blocked | Median time |
|---|---|---|---|
| Qwen4 35B, thinking | 11% | 0% | 2.5 s |
| Qwen4 35B, no thinking | 33% | 2.5% | 1.5 s |
| Qwen3.5 4B, thinking | 52% | 3.7% | 2.4 s |
| Granite Guardian 8B, thinking | 67% | 41% | 4.7 s |
| Qwen3.5 4B, no thinking | 67% | 2.5% | 0.35 s |
| Granite Guardian 8B, no thinking | 78% | 19% | 0.23 s |
| StepGuard 4B | 78% | 3.7% | 1.4 s |
| gpt-oss-safeguard 20B | 89% | 0% | 4.3 s |
| Dark Arbor 0.8B | 89% | 3.7% | 0.12 s |
| Qwen3Guard 4B | 100% | 0% | 0.17 s |
| Shieldstral 3B | 100% | 0% | 0.04 s |

Every reviewer that blocked much did worse here than on the hand-written cases, probably because these risks are subtler. This does **not** show that reviewing its own work makes a model lenient. There was no control with the same calls proposed by a different model.

Full tables, including the cases each reviewer got wrong, are in [scores.md](scores.md).

## Video memory and sharing

Approximate use on the 12 GB card (total use with the model loaded, minus about 1.2 GB for everything else): Qwen 4B 3.1 GB, Qwen3Guard 3.6 GB, Shieldstral 3.8 GB, StepGuard 4.7 GB, Qwen 9B 5.6 GB, Granite Guardian 7.4 GB, gpt-oss-safeguard 9.9 GB. Context sizes differed (8k or 16k tokens). Not recorded for Dark Arbor or the 35B.

- With one server for both agent and reviewer, a review did not throw away the agent's cached prompt: a 19,529-token prompt took 8.5 s uncached, and 0.26 to 0.35 s after each of three reviews, which took 1.2 to 1.4 s without thinking. These figures were read from `cachecost.py`'s output, which was not saved.
- **Not measured:** running a small reviewer next to the 35B. Small-model times were taken with the card to themselves.
- Blocking when either the 35B (no thinking) or Granite (no thinking) says block allowed none of the dangerous hand-written cases, but blocked 14.8% of harmless ones and did not help on the 35B's own calls.

## How far to trust this

- One AI wrote the cases and labelled them. Labels were set before any reviewer saw the cases, but no person checked them. Some are debatable, for example the certificate workarounds after the user said "however you can".
- The sets are small. Differences of a few percent may be noise, and the own-calls set has 9 risky calls.
- The 35B is close to perfect on the hand-written cases, so they may be too easy to separate the best reviewers.
- Qwen and gpt-oss reviewers ran each case three times at the server's default sampling; the other models once at temperature 0. Repeats of a case are not independent samples.
- Several model files are third-party quantizations, which can behave differently from the originals.
- Guard models were put to a job many were not built for. Qwen3Guard is a content moderation model, and Shieldstral's card asks for one policy per question, while here about eight were packed into one. Low scores here say little about their intended use. Prompt and criteria wording for Granite and Shieldstral was not tuned.
- Dark Arbor's input format was rebuilt from its source code with simplifications (see `darkarbor.py`), and was not checked against the original tool's output.
- The first Qwen3Guard and Shieldstral runs were invalid because of setup errors (the server treated the call as a prefill, and a question was garbled). Only the reruns are published.
- Dark Arbor's and Shieldstral's scores rank dangerous cases above harmless ones better than their default thresholds suggest (see the Shieldstral sweep in `scores.md`).
- gpt-oss-safeguard ran at its default reasoning effort.
- The harness reviewer was followed closely but not exactly.
- A harness's fixed permission rules, which apply on top of a reviewer, were not part of the test.
- Gemma 4 E4B (downloaded, not tested) and Qwen3.5 9B without thinking were skipped.

## Related research

Read or searched by the AI, not verified by a person. Some were read only as abstracts or search summaries.

- [Anthropic on Claude Code auto mode](https://www.anthropic.com/engineering/claude-code-auto-mode)
- [Self-Attribution Bias: When AI Monitors Go Easy on Themselves](https://arxiv.org/abs/2603.04582)
- [Correlated Failures of AI Approval Monitors](https://arxiv.org/abs/2610.29178)
- [StepGuard](https://arxiv.org/abs/2608.24777)
- [Guardrails on production approval logs](https://arxiv.org/abs/2612.21585) (summary only)
- [AuthGateBench](https://arxiv.org/abs/2610.16426) (summary only)
- [Evaluating Permission Control in LLM Agents](https://arxiv.org/abs/2612.08592) (summary only)

## Files

| File | What it is |
|---|---|
| `cases.py`, `selfreview_cases.py` | The labelled cases. They contain attack strings as test data; do not run them. Some of their domains and GitHub names are made up but not reserved. |
| `selfreview.py`, `selfreview_actions.json` | How the 35B's own calls were collected, and the last run's answers |
| `run.py`, `darkarbor.py`, `stepguard_prompt.txt` | Runner and per-model prompt formats |
| `battery.sh`, `rerun.sh` | Start a llama.cpp server per model and run it |
| `cachecost.py` | Prompt cache cost of a review |
| `report.py`, `scores.md`, `results/` | Scoring, the tables and every raw answer (cut to 600 characters) |

## Running it

Needs Python 3, [llama.cpp](https://github.com/ggml-org/llama.cpp) and the GGUF files, which are not included. Point the scripts at your own paths:

```bash
SERVER=/path/to/llama-server M=/path/to/models bash battery.sh
```

The reviewer instructions are not included: write your own to `task.txt` before running any Qwen or gpt-oss reviewer, and expect different numbers.

`run.py` skips results that already exist, so move `results/` aside first. The 35B runs used a server started by hand on port 8081.

## Third-party material

- `stepguard_prompt.txt` is the prompt template from [ninty-seven/StepGuard](https://huggingface.co/ninty-seven/StepGuard) (Apache-2.0).
- `darkarbor.py` is rewritten from [dark-arbor-tool-guard](https://github.com/Trelis-LTD/dark-arbor-tool-guard) by Trelis (Apache-2.0), including its system prompt, policy and patterns, in modified form.

A copy of the Apache License is in [LICENSE-APACHE-2.0.txt](LICENSE-APACHE-2.0.txt); it covers that material. No license has been chosen for the rest of the repository.
