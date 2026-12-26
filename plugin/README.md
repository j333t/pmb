# PlusMinusBang (PMB)

Write down reasoning, decisions and hard-won experience in plain text. One symbol
at the start of a line says what kind of thought it is. Indent a line to respond
to the one above it.

| Symbol | Means |
|---|---|
| ` + ` | A point in favour |
| ` - ` | A point against |
| ` ! ` | A caution: something to be careful about |
| ` * ` | A fixed condition nobody in the discussion can change |
| ` ? ` | Something you don't know and need to find out |
| ` ~ ` | A doubt or a hunch you can't confirm or explain yet |
| none | A plain fact or context |

## Example

```pmb
Open the second location? [2026-03-04]
+ Current place runs at 95% capacity
- Needs ₹30L upfront
  + We have ₹45L saved
  ! Want to keep six months of runway
* Lease is three years, no exit clause
? Is there a smaller unit on the same street
```

## What the plugin does

It adds one skill, `pmb`. With it, Claude can:

- **Write** its analysis of a decision or a tradeoff in PMB
- **Convert** a messy dump of your thinking into PMB, without adding reasons you
  didn't give
- **Read** PMB in your files, and keep its structure when editing them

Type `/pmb`, say "pmb this", or ask for pros and cons.

The plugin is one text file of instructions. It runs no code, connects to nothing,
and collects no data.

## Install in Claude Code

```
/plugin install plusminusbang --marketplace j333t/pmb
```

## More

The full notation is at [plusminusbang.com/pmb.md](https://plusminusbang.com/pmb.md).
Public domain (CC0).
