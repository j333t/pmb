# The PlusMinusBang agent skill

A drop-in skill that teaches an AI agent to read, write, and convert
PlusMinusBang. Public domain — copy it anywhere.

## Claude Code plugin

In Claude Code, type:

```
/plugin install plusminusbang --marketplace j333t/pmb
```

Then type `/pmb`, or say "pmb this". If you already have the skill from one of the
ways below, remove it first, or you'll have two copies.

## Any agent

```sh
npx skills add j333t/pmb
```

Works with Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini and others.

## Claude Code, by hand

For every project:

```sh
mkdir -p ~/.claude/skills/pmb
curl -o ~/.claude/skills/pmb/SKILL.md https://plusminusbang.com/skills/pmb/SKILL.md
```

Or for one project only, commit it to the repo:

```sh
mkdir -p .claude/skills/pmb
curl -o .claude/skills/pmb/SKILL.md https://plusminusbang.com/skills/pmb/SKILL.md
```

Then say "pmb this", or just ask for a decision — the skill triggers on its own.

## Updating

If you installed the plugin, turn on auto-update once: in Claude Code, type
`/plugin`, open **Marketplaces**, select `pmb`, and turn on auto-update. To update
by hand instead, run this in your shell:

```sh
claude plugin update plusminusbang@pmb
```

If you installed with `npx skills add`:

```sh
npx skills update pmb
```

If you installed by hand, run the same `curl` command again.

## Claude.ai

[Add the plugin from Anthropic's directory](https://claude.ai/customize/plugins/id/39c53ebb-c370-4c18-998a-4174126615a4%40anthropic-plugin-directory). New versions arrive by
themselves.

## Anything else

`SKILL.md` is plain markdown with YAML frontmatter. The body works as-is in:

- A **project instruction** or **custom GPT** — paste the body.
- An **`AGENTS.md`** or **`CLAUDE.md`** — paste the body, or just link it:
  `Reasoning notation: https://plusminusbang.com/pmb.md`
- A **system prompt** — use the smaller single-purpose prompts instead:
  [reader](../prompts/reader.txt), [writer](../prompts/writer.txt),
  [converter](../prompts/converter.txt).

## What it does

**Read** — parses PMB it encounters, and preserves it through edits instead of
flattening it to prose.

**Write** — emits reasoning as a fenced ```pmb block, deal-breakers first,
marking genuine unknowns rather than inventing support for them.

**Convert** — restructures a prose dump without adding reasons you didn't give.
This is the one that removes the blank page.
