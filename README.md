# AI-based Log Analyzer for HotStuff: session data

This repository contains the chat sessions from the experiments in the master's thesis
**"AI-based Log Analyzer for HotStuff"**. The thesis text is not part of this repository.

## What is here

We generated logs from two consensus protocols and asked several AI agents to analyse them.
This repository contains **only the exported sessions** (prompts and answers), not the logs themselves.

| Protocol | Runs | Folder |
|---|---|---|
| HotStuff | 4 runs | `HotStuff/` |
| BFT-SMaRt | 4 runs | `bftsmart/` |

The logs have no wall-clock timestamps, so all comparisons use line order and protocol
counters (views, consensus IDs, regencies).
## How to generate the logs
The logs are not included, but you can generate similar logs yourself. We downloaded the
implementations of the two protocols from GitHub and ran each of them four times locally
(on Windows Subsystem for Linux, Ubuntu 20.04), saving the output of each run in a separate log file.

HotStuff (Go): https://github.com/relab/hotstuff. We ran it locally with four replicas and debug
logging enabled.
BFT-SMaRt (Java): https://github.com/bftsmart/library. We ran it locally with four replicas and one
client that submitted 1,000 operations.

Because the executions are not identical, every run gives a different log, and the results of the analyses may differ from ours.

## AI agents

| Agent | Model | Used for |
|---|---|---|
| GitHub Copilot | GPT-6 Luna | combined prompt, separate prompts, step-by-step prompt, general prompt |
| ChatGPT | GPT-6 Sol | HotStuff and BFT-SMaRt (BFT-SMaRt also repeated in a new conversation) |
| Claude | Claude Sonnet 5.5 | HotStuff and BFT-SMaRt |
| Baseline | MAI-Code-1.1-Flash, GPT-6 Luna | simple baseline without our prompts |

## Folder structure

- `HotStuff/`: exported sessions for the HotStuff logs, one file per agent or prompt
  (`Claude.md`, `chatgpt.md`, `combined.md`, `seperate_prompt_one_session.md`, baseline files, and so on).
- `bftsmart/`: exported sessions for the BFT-SMaRt logs (`Claude.md`, `chatGPT.md`,
  `chatgpt_repeat_answer.md`, `Combined.md`, `step_by_step.md`, and so on).
- `general_prompt.md`: the general prompt, which contains the tasks but no protocol information.

`.md` files are readable copies of the chat sessions. `.json` files are the raw exports.

## Notes

- The logs are not included. Line numbers, counts and scripts in the answers refer to the
  original log files and cannot be re-run from this repository alone.
- The agents ran in separate sessions, except the separate prompts for HotStuff, which were
  given in one session.
- The answers are the agents' raw output. They may contain errors. How we checked them is
  described in the thesis.
