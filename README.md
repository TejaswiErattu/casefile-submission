# Casefile

An incident investigator for unfamiliar tool servers. Entry for the NVIDIA Developer Live Agent Gauntlet, January 2027 (agent id `casefile`).

Casefile treats every challenge as a case: collect evidence, test it, reach one conclusion, and show where it came from.

## How it works

| Part | Job |
|---|---|
| Runtime | Registers, waits for GO, submits once. A watchdog sends the best draft if time runs short |
| Logic | Two models translate the clues into constraints; ordinary code finds the order and checks that it is the only one |
| Research | Discovers tools from their schemas, follows leads between them, decodes hidden text with code, checks the answer format |
| Images | Reads the brief, edits, restores original pixels where that is safe, checks the result, retries once if it is wrong |
| Guard | Plain rules that check every tool call before it runs. Tool output is evidence, never instructions |
| Report | Writes a timeline with sources after the answer is in, with no extra model calls |

NVIDIA Nemotron 3 Super is the first choice for most web research (comparison questions start with Gemini) and one of the two clue translators. Models are picked from the live roster at run time.

## Files

`casefile-submission.tar.gz` and its `.sha256` are the packaged agent, built with the starter kit's packager.

    shasum -a 256 -c casefile-submission.tar.gz.sha256

## Credits

- [Agent Gauntlet starter kit](https://github.com/HarshiniVenkat/NVIDIA-Live-Agent-Gauntlet) (Apache-2.0): `arena_clients/`, `base_strategy.py` and `model_selector.py` are used unchanged; `my_strategy.py` is modified. License text: `LICENSE`.
- [NemoSentinel](https://github.com/haranadhar/nemo-sentinel) (Apache-2.0): its mock arena was adapted for our private testing. It is not part of the submission.
- Ideas, no code: public entries by [Proofable](https://github.com/proofable/agent-gauntlet) (checking each tool call), [SkyNet](https://github.com/mrbranan/skynet-agent-submission) (solving ordering puzzles with code) and [Aitherium](https://github.com/Aitherium/aitherium-submission) (restoring untouched pixels after an edit).
- Built with [Claude Code](https://claude.com/claude-code).
