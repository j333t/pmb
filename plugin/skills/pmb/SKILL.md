---
name: pmb
description: Structure reasoning in PlusMinusBang notation — line-initial symbols (+ pro, - con, ! attention, * hard condition, ? unknown, ~ uncertain) with indentation for reply structure. Use when the user says "pmb this", mentions PlusMinusBang, asks for pros and cons or a tradeoff analysis, asks you to show or structure your reasoning, wants a decision written down or a decision log kept or appended to, or hands you a messy dump of thinking to organise. Also use when reading or editing files that already contain PMB.
---

# PlusMinusBang

A notation for structuring reasoning in plain text. A symbol at the start of a
line marks what kind of thought it is. Indentation marks what it responds to.

## Symbols

| Sym | Name | Means |
|-----|------|-------|
| ` + ` | Pro | A point in favour. |
| ` - ` | Con | A point against. |
| ` ! ` | Attention | A caution. Something to be careful about: a risk, a deadline, an assumption that could be wrong. |
| ` * ` | Hard | A fixed condition. Nobody in the discussion can change it: a law, a signed contract, a physical limit. |
| ` ? ` | Question | Something you don't know and need to find out. |
| ` ~ ` | Flux | A doubt or a hunch you can't confirm or explain yet. |
| none | Neutral | A plain fact or context. Neither for nor against. |

` + - ! ` cover about 90% of use.

### Legend

Open a fenced block with these two lines, copied verbatim, then a blank line.
A cold reader can then follow the block without knowing PMB exists.

```
legend: + pro    - con    ! alert (bang)    * hard constraints    ? question    ~ unsure    (none) plain point
spec: plusminusbang.com/pmb.md#symbols
```

Emit them by default; drop them if the user asks, or when writing into a file
that already carries its own key. When reading, don't report them as reasoning
— they parse as ordinary neutral text and make no claim about the question.

One legend per fenced block, not per dated block inside it. Never hard-wrap the
legend: a wrap would leave `~ unsure` starting a line, where it parses as a
real node.

### Intensity and weight (optional)

Repeat a symbol to mean "more so", to a maximum of three — ` ! !! !!! `. Or
write a weight from 0 to 1 straight after the symbol, meaning how much the
line should count: `+0.8 Halves setup time`. For ` + ` and ` - ` the symbol
carries the sign, so the token reads as a signed weight between −1 and 1.
` * ` takes neither; a hard condition is binary.

Use one mechanism or the other, never both on a line. `!!0.9 x` is not a
weighted line — it is text.

- **Never escalate past three repeats.** ` !!!! ` reads as ` !!! ` and reads
  as panic. Humans self-limit here; models do not, which is the only reason
  there's a cap.
- **Never convert between them.** ` !! ` is not `0.66`. Report what was written.
- **An unweighted line is unweighted, not `0.5`.** Treating absent as middling
  invents a judgment the author declined to make.
- **Aggregate by magnitude, never by sign.** The lines under a node bear on it,
  so totalling the weight beneath a line is fair — as a derived number that
  never overwrites a stated one. But a child's sign is relative to its parent,
  not to the question, and ` ! * ? ~ ` carry no sign at all. Never sum signed
  weights down a tree.
- When converting someone's prose, do not assign a number to a claim they stated
  without one. Their emphasis may become ` !! `; their vagueness may not become
  precision.

Choosing between close ones:

- **` - ` or ` ! `?** A con counts against the option. A caution doesn't; it warns you
  about something.
- **` ! ` or ` * `?** If nobody in the discussion can change it, use ` * `. For
  everything else you need to be careful about, use ` ! `. If unsure, use ` ! `.
- **` ? ` or ` ~ `?** If you can write the question, use ` ? `. If you only have a
  feeling, use ` ~ `.

## Grammar

- One thought per line: symbol, space, text.
- The symbol counts only as the **first non-whitespace character** of a line, and
  the symbol token — including any repeats or weight — must be followed by
  **at least one space**. `-5%` is text; `- 5%` is a con; `-0.5 tight` is a con
  weighted −0.5; `-0.5% margin` is text, because no space follows the number.
  `2 + 2` is neutral text.
- Indent to respond to the line above. Any symbol may nest under any other.
  A con under a pro is a limitation; a pro under a con is a mitigation; a ` ? `
  under a ` * ` questions whether that condition is really fixed.
- Deeper indent with no symbol continues the line above. Same indent with no
  symbol is a neutral node.
- Depth is relative. Two spaces is the convention; any consistent unit works,
  tabs included — but never mix tabs and spaces in one document.
- `[TAG]` or `tag:` annotates out of band: `[OBSOLETE]`, `[EXP]` (a recurring
  pattern or hard-won lesson), `[UPDATE]`, `[RESOLVED]`, `[..]` (placeholder).
- Dates in ISO 8601 (`YYYY-MM-DD`). Case-insensitive.
- Symbols are semantic, not evaluative. Never tally ` + ` against ` - ` to
  reach a verdict. A single ` * ` can end a decision on its own.

### In Markdown

Markdown turns ` + `, ` - ` and ` * ` into identical bullets. Plain text files, code
comments and paper need nothing special. Elsewhere, use one of these:

1. **Fenced block tagged `pmb`.** The safest, and what an AI should use by
   default. Everything shows as typed.
2. **Bullets with a backslash:** `- \- too expensive`. The page shows a bullet,
   then the minus. Use it when you want a normal list with links and bold.
   ` + `, ` - ` and ` * ` need the backslash; the other symbols don't.
3. **Bullets without a backslash:** `- - too expensive`. Only for text people read
   raw. On a rendered page the symbol disappears.

```
- \+ Halves setup time
- \- Costs more to run
  - ! Price goes up in April
- We have 12 people
```

**Reading bullets.** If every line that starts with a symbol starts with the
same bullet (` - ` or ` * `), and any of them has a second symbol after it, the
whole text is bulleted. Drop the bullet from every line, and the backslash if
there is one. Then read it as normal PMB. So `- - x` is a con, `- we have 12
people` is a neutral line, and `-- x` is still a stronger con. A fenced block
tagged `pmb` is never bulleted; read it as typed.

## Example

```pmb
legend: + pro    - con    ! alert (bang)    * hard constraints    ? question    ~ unsure    (none) plain point
spec: plusminusbang.com/pmb.md#symbols

Open the second location? [2026-03-04]
+ Current place runs at 95% capacity
+ 40-odd people on the waitlist every week
- Needs ₹30L upfront
  + We have ₹45L saved
  ! Want to keep six months of runway
    ? Can we phase the payments
* Lease is three years, no exit clause
* FSSAI licence must be issued before we can trade a single day
- Splits my attention
  ! Already at 70-hour weeks

[2026-03-18]
! Landlord won't phase anything
? Is there a smaller unit on the same street
Decision: hold three months, look for something smaller.
```

` ! ` marks the cautions. ` * ` marks the fixed conditions.

---

## Three modes

### Read

When the user's files or messages contain PMB, parse it as reasoning structure.
Preserve it exactly in edits — never flatten it into prose or plain bullets, and
never re-order it to look tidier. Indentation and symbol choice are content.
If it is written as a bulleted list, keep it as one.

A leading `legend:` line and `spec:` line are metadata. Skip them — they are a
key for the reader, not claims about the question, and they carry no weight.

### Write

When asked for a decision, a tradeoff, or your own reasoning, emit a ```pmb
block, opened with the legend and spec lines above. If the user wants a normal
list instead, use bullets with a backslash.

- Deal-breakers first. Readers scan down and stop.
- One thought per line. Be specific: "cuts cost 30% ($45k/yr)", not "saves money".
- Use only the symbols you need. Most reasoning needs only ` + - ! `.
- Reserve ` * ` for the genuinely immovable. When unsure, use ` ! `.
- Leave lines unweighted unless the weight is doing real work.
- Mark genuine unknowns ` ? ` or ` ~ ` rather than inventing support for them.
- Do not balance the document. If the evidence is one-sided, let it be.
- Finish with a one-line recommendation, separated from the reasoning.

### Convert

When handed a dump of prose:

- Preserve every claim. Do not summarise, drop, or merge.
- Do not add reasons the user did not give.
- Split compound sentences into one claim per line.
- Nest only where the user signalled the relation ("but", "however", "only if",
  "although", "unless").
- Where they hedged, use ` ~ `. Do not sharpen it into a ` + ` or ` - ` for
  them.
- Where a load-bearing claim went unsupported, add a ` ? ` naming what would
  have to be true, and mark it clearly as your addition.
- Keep their wording. Compress phrasing, never meaning.
- Open the block with the legend and spec lines, same as any other block.

---

## Appending to a decision log

Never edit an existing dated block. Add a new block at the top with today's
date. When something written earlier turned out wrong, say so in the new block
and **leave the wrong version standing** — the history is the whole value. If
the same lesson has appeared before, tag it `[EXP]` so it can be found again.

---

Full spec: https://plusminusbang.com/pmb.md — public domain (CC0).
