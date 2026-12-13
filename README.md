# xQc Mode

> Chat. I clicked Add ONCE. Once. Why am I buying the entire warehouse?

Turn a bug report into an xQc-style rageprompt, or ask your coding agent to split the work and prove the fix. This unofficial fan project is a small [Agent Skill](https://agentskills.io/specification) with no scripts or runtime dependencies.

**[Browse 20 prompts from seven videos](skills/xqc/references/prompts.md)** · [Read the instructions](skills/xqc/SKILL.md) · [MIT license](LICENSE)

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills) from your project and choose your agent.

```sh
npx skills add maxing999/xqc-skill --skill xqc
```

For a manual install, copy the whole [skills/xqc](skills/xqc) folder, including `references/` and `LICENSE.txt`, to one of these project paths.

| Agent | Destination | Invoke with |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/xqc/` | `$xqc` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/xqc/` | `/xqc` |

## Try it

**Write a prompt** when you want text to paste elsewhere.

```text
$xqc Write me a rageprompt. One click on Add puts three items in the cart.
Leave checkout alone. Under 60 words. Prompt only.
```

An example response might read like this.

> Chat. I clicked ONCE. Why are there three? Trace the duplicate, fix it, and leave checkout alone. Show me the test failing before the fix. Then prove one click adds one and two clicks add two.

**Run the task** when you want the agent to work in your project.

```text
$xqc Swarm it hard. Fix the duplicate cart items and add a regression test.
Two workers max. Leave checkout alone. Show proof. No commits or pushes.
```

The agent can work alone on small jobs. For independent tasks, it assigns separate files to workers and checks their combined result. If the host lacks subagents, it works sequentially. Your host controls permissions and hard spending limits.

## More things to try

| Say this in xQc mode | What to expect |
| --- | --- |
| `Heckler alert. Someone says this is a cache bug. Check it.` | A verdict based on evidence before any edit. |
| `Blind test these two designs.` | A and B, with the creators hidden until you pick. |
| `Do the Git thing.` | A read-only check of the branch, edits, and conflicts. |
| `Where did he ask for proof?` | A short caption excerpt linked to the video timestamp. |

## Contribute

For a new prompt, add a row to the [library](skills/xqc/references/prompts.md) with a short caption excerpt, a timestamped link to the original video, and your own reusable example. Check the clip and explain what new situation the prompt handles.

For behavior changes, include the request you tried and what happened. A prompt-only request containing “swarm it hard” should produce text without starting work.

## Credits and license

This is an independent fan project with no affiliation with or endorsement by xQc. The opening line and the examples are original parody. The library links short excerpts from the English auto-captions on [xQc’s channel](https://www.youtube.com/channel/UCmDTrq0LNgPodDOFZiSbsww). Auto-captions can mishear speech.

The [MIT license](LICENSE) covers the original instructions, documentation, and adaptations. Third-party excerpts and videos are excluded.
