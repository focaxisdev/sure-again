# Sure Again?

## Is your agent giving you 100%, or did it just delete “maybe”?

![Sure Again? poster: the word MAYBE is crossed out in red in I’M MAYBE RIGHT.](sure-again-poster.png)

A one-file Agent Skill that makes an AI question its own answer before sending. It looks for a concrete reason to change its mind, then stops when the conclusion holds up across three consecutive reviews.

[繁體中文](README.zh-TW.md) · [Read the skill](SKILL.md) · [Download a release](https://github.com/focaxisdev/sure-again/releases)

## What it does

1. Draft an answer. The draft doesn't count as a review.
2. Check the original request and evidence. Look for one counterexample, missed requirement, or verifiable fact that could change the conclusion.
3. Send the answer after **three reviews in a row agree on the conclusion and any decision-changing caveat**. A substantive change restarts the count; different wording doesn't.
4. Stop after **five reviews total**. If it hasn't settled, say what's unresolved instead of guessing.

No script, extra agent, API key, or background service. The checks happen inside the agent running the skill; they aren't separate model calls.

## Try it

Download and extract the source archive from [Releases](https://github.com/focaxisdev/sure-again/releases). Copy the extracted `SKILL.md` into a folder named `sure-again` in your project:

| Agent | Project path | Example invocation |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/sure-again/SKILL.md` | `$sure-again Stress-test this answer before sending it.` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/sure-again/SKILL.md` | `/sure-again Stress-test this answer before sending it.` |

You can also paste the file's instructions into a chat to try the approach without installing anything.

## A small example

> “Can we ship Friday if QA finished Thursday? Sign-off from Legal is also required, but we don't know its status.”

A draft might say “yes.” The first review catches the missing condition and changes the answer to “not yet confirmed.” The next two reviews check whether there's any evidence or exception that changes that conclusion. It can then answer: **QA is done, but Friday isn't confirmed until Legal signs off.**

This is an illustration, not a measured performance result.

## When to use it

Try it when an overlooked condition could change a recommendation, explanation, or code review. Skip it for routine answers that don't need another pass. Using it can add time and tokens. The same model can still repeat the same mistake: **three rounds of agreement are not proof**. Check important facts against a source.

If you try it, open an issue with an example where it caught something real or got stuck repeating a mistake. Please use public or synthetic examples.

[MIT License](LICENSE)
