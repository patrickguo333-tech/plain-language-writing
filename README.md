# Plain Language Writing

English · [简体中文](README.zh-CN.md)

**“You lost me.”**

Use `/lost` in Claude Code or Hermes Agent, or `$lost` in Codex.

**Beta 0.4.0** · Send the command on its own to simplify the last answer. Add a passage to edit that text instead. The same rules apply to English and Chinese. Lead with the answer. Keep conditions, numbers and exceptions.

| Goal | Example |
| --- | --- |
| Simplify the last English or Chinese answer | `/lost` |
| Edit both halves of a bilingual notice | Type `$lost` and paste both versions. Each keeps its language. |
| Get two versions of a single passage | `/lost Chinese first, then English.` |
| Keep the original language and an exact field name | `$lost Make it clearer. Keep refund_status unchanged.` |

To try the idea before installing, paste this prompt.

> Say that again in plain language. Keep the language of your last reply, the facts, and any limits. Give me just the rewrite.

**Before**

> Requests received prior to noon on a business day will undergo review on the date of receipt.

**After**

> If we receive your request before noon on a business day, we’ll review it that day.

“Review” matters. The original gives no deadline for a decision. If you need both languages, ask for them explicitly. For example, “Give me the Chinese version first, then the English version. Keep the same conditions in both.”

## Write from notes

A report says the team finished a pilot to spot orders with missing stock and plans to expand it. How much can you say?

- **With only the report**, write “The team finished testing a way to flag orders with missing stock. It plans to expand the trial.”
- **With supporting records**, you can be more specific. “In a four-hour trial on two lines, the team flagged six orders before picking. Previously, staff discovered shortages at packing. The main warehouse hasn't started using the check. The team plans to expand the trial.”

Only include numbers the records support. When drafting a message for someone, check the last line for promises they never made.

## Compare two replies

Ask once as usual. Start a fresh chat, call the skill by name, and use the same facts. Check the first sentence, the numbers, and the limits of the claim.

> Write two sentences for a store manager. Two stores tested automatic refunds. Of 48 refunds, 45 arrived within five minutes and three are still under review. We didn't measure how long the old process took. Can we say refunds are faster?

A careful answer might read “We can't say refunds are faster because we didn't time the old process. Across two stores, 45 of 48 refunds arrived within five minutes and three are still under review.”

Try the same task for an engineer who needs the exact name `refund_status`. Check that the name stays intact and the three pending refunds do not become three failures.

**Before forwarding a reply**, read the first sentence on its own. Some models still make a broad promise and put the conditions later. Check the last line for an offer or a deadline you never agreed to.

## Install

**Upgrading to 0.4.0?** If you installed `plain-language-writing` or `shuo-ren-hua`, back up the old folder and move it out of your skills directory. Remove only the corresponding optional reminder. The installer leaves other folders alone. Generate a new reminder after installing if needed.

Download and extract the ZIP from **Code → Download ZIP**. Open a terminal in the folder with `setup_skill.py`. You need Python 3.9 or later. Choose one command below. Leave off `--install` to preview the destination. The installer stops if the folder already exists.

| Tool | Install | Start a new chat and type this before your task |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `python3 setup_skill.py codex --install` | `$lost` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `python3 setup_skill.py claude --install` | `/lost` |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) | `python3 setup_skill.py hermes --install` | `/lost` |

On Windows you can use `py -3` in place of `python3`. For a manual install, copy the entire [lost folder](skills/lost/) to `~/.agents/skills/` for Codex, `~/.claude/skills/` for Claude Code, or `~/.hermes/skills/` for Hermes. If you use multiple profiles, check the preview first.

To try it in Claude Code without installing, run `claude --plugin-dir .` from the repository root, then use `/lost:lost`.

## Optional reminders

Call the skill by name when you need it. Your agent may also select it automatically. If you want a reminder on each prompt, the local script reads the first line that starts with `> ` in the installed [SKILL.md](skills/lost/SKILL.md).

After installation on macOS or Linux, choose one command below. **It only prints settings.** Review the paths, then add the new entry to the event list in your configuration file. Keep any existing entries and avoid adding the same script twice.

| Preview | Default configuration file | Event |
| --- | --- | --- |
| `python3 setup_skill.py codex --hooks` | `~/.codex/hooks.json` | [UserPromptSubmit](https://learn.chatgpt.com/docs/hooks#userpromptsubmit) |
| `python3 setup_skill.py claude --hooks` | `~/.claude/settings.json` | [UserPromptSubmit](https://code.claude.com/docs/en/hooks#userpromptsubmit) |
| `python3 setup_skill.py hermes --hooks` | `~/.hermes/config.yaml` | [pre_llm_call](https://hermes-agent.nousresearch.com/docs/user-guide/features/hooks) |

Start a new chat and review any trust prompts. In Hermes, check `hermes hooks list`. If Hermes delegates a task to Claude Code, each tool reads its own settings. Claude Code's [`--bare` mode](https://code.claude.com/docs/en/cli-reference) skips automatic discovery of personal settings.

The script reads the event locally. It does not connect to the network, save conversations, or edit project files. The host handles the conversation under its own settings. A reminder cannot guarantee that a model follows every instruction.

**To uninstall or upgrade**, remove only the reminder entry you added. Back up the installed `lost` folder and move it out of the skills directory. To upgrade, install the new version afterward.

## Where the examples come from

The quick rewrite takes its cue from [pstack’s `/bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md). The skill keeps the source language and can edit both parts of a bilingual reply. The writing examples also draw on [pstack’s technical writing guide](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md) and [Google’s guide to choosing words](https://developers.google.com/tech-writing/one/words).

[PrefEval](https://arxiv.org/abs/2502.09597) studies how models follow preferences across conversations. The optional reminder lets you try that idea on your own tasks.

[MIT License](LICENSE)
