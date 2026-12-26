# PlusMinusBang (PMB) v1.3.0

A notation for structuring reasoning in plain text. A symbol at the start of a
line marks what kind of thought it is. Indentation marks what it responds to.

Public domain (CC0). Canonical: https://plusminusbang.com/pmb.md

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

` + - ! ` cover about 90% of use. Start there.

- **` - ` or ` ! `?** A con counts against the option. A caution doesn't; it warns you
  about something.
- **` ! ` or ` * `?** If nobody in the discussion can change it, use ` * `. For
  everything else you need to be careful about, use ` ! `. If unsure, use ` ! `.
- **` ? ` or ` ~ `?** If you can write the question, use ` ? `. If you only have a
  feeling, use ` ~ `.

## Legend

Open a fenced block with these two lines, verbatim, then a blank line:

```
legend: + pro    - con    ! alert (bang)    * hard constraints    ? question    ~ unsure    (none) plain point
spec: plusminusbang.com/pmb.md#symbols
```

They exist so someone who has never heard of PMB can read the block anyway.
That is the whole job — a key, carried with the thing it unlocks.

Optional, and recommended wherever a stranger might land — a README, a shared
doc, a block pasted into a chat. Drop it where the reader is already inside the
notation: your own decision log, a file that carries its own key. Neither line
begins with a symbol, so both are ordinary neutral text under the grammar
below. Nothing about parsing changes, and no parser needs a new rule.

- **One legend per fenced block**, at the top. Not per dated block inside it.
- **Never hard-wrap it.** Wrapped, ` ~ unsure ` would start a line and parse as
  a real node. The line is long on purpose; let it scroll.

## Intensity and weight

Both optional. Skip this on first read — ` + - ! ` and indentation are the whole
notation.

**Repeat a symbol** to mean "more so", up to three. A fourth just reads as three.

```pmb
! Worth watching
!! Worth watching closely
!!! Drop everything
```

**Or write a weight** — 0 to 1, straight after the symbol, for how much the
line counts.

```pmb
+0.8 Cuts delivery time in half
-0.3 Marginally more expensive to run
!0.9 Contract renews automatically unless we act by the 30th
```

` + ` and ` - ` supply the sign, so the token reads as −1 to 1. For ` ! ? ~ `
it's magnitude only. **` * ` takes no weight and never repeats** — a hard condition
holds or it doesn't. Use one mechanism or the other, never both: `!0.9 x` is
weighted, `!!0.9 x` is text.

A weight is about its own line, measured against the line it responds to, and
nothing computed later overwrites it. Mainly for machines — most people never
write one, and an unweighted line claims nothing about weight. **It does not
mean 0.5.**

## Grammar

- One thought per line: symbol, space, text.
- The symbol must be the line's **first non-whitespace character**, and the
  token must be followed by **at least one space**.
  `-5%` is text; `- 5%` is a con; `-0.5 tight` is a con weighted −0.5;
  `-0.5% margin` is text, because no space follows the number.
  Mid-line symbols are text: `2 + 2` parses as neutral.
- Indent to respond to the line above. Any symbol may nest under any other.
- Nesting means "this is about that": a con under a pro is a limitation, a pro
  under a con a mitigation, a ` ? ` under a ` * ` asks whether that condition
  really is fixed.
- Deeper indent with no symbol continues the line above, joining it with a
  single space. Same indent with no symbol is a neutral node. Blank lines carry
  no meaning and never close a node.
- Depth is relative. Two spaces is the convention; any consistent unit works,
  tabs included. Don't mix units — a mixed document still parses, but not always
  the way your editor draws it.
- `[TAG]` or `tag:` annotates out of band: `[OBSOLETE]`, `[EXP]` (a recurring
  pattern or hard-won lesson), `[UPDATE]`, `[RESOLVED]`, `[..]` (placeholder).
- Dates in ISO 8601 (`YYYY-MM-DD`). Case-insensitive. No terminator, and no
  header beyond the legend above.

## Time

Append, don't delete. Old reasoning is the record of how you actually thought.
Date decision points, add new dated blocks above old ones, leave the old intact.
Being visibly wrong on the record is the point, not a defect — it is the only
way to find out which of your reasoning patterns keep failing.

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

` ! ` marks the cautions — runway, hours, the landlord. ` * ` marks the fixed
conditions — the lease and the licence.

## In Markdown

Plain text, code comments and paper need nothing special. Markdown turns ` + `,
` - ` and ` * ` into identical bullets, so there, use one of these:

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

## For machines

- **Emit PMB inside a fenced block tagged `pmb` by default.** If the user wants a
  normal list, use bullets with a backslash. See [In Markdown](#in-markdown).
- **Report what was written.** ` !! ` is not `0.66`; give `intensity: 2` or
  `weight: 0.9` and leave the other absent. Unweighted is unweighted, not `0.5`.
  Never overwrite a stated weight from a node's children, parent or siblings,
  and never normalise siblings to sum to 1. Inventing any of it fabricates a
  judgment the author declined to make.
- **Aggregate magnitudes, never signs.** The lines under a node bear on it, so
  totalling the weight beneath one is fair — as a *derived* value that never
  replaces a stated one. But a child's sign is relative to its parent, not to
  the question: `+ We have 45 lakh saved` under `- Needs 30 lakh upfront` is
  favourable to the decision while rebutting the con. The referent inverts each
  level down, and ` ! * ? ~ ` carry no sign at all, so a signed sum is undefined.
- **A legend is not a claim.** A leading `legend:` or `spec:` line parses as
  ordinary neutral text — nothing special is required of you. Just don't report
  it as reasoning about the question, and don't let it parent what follows.
- Preserve unrecognised leading symbols as text rather than dropping the line.
- Symbols are semantic, not evaluative. Don't count ` + ` against ` - ` to reach a
  verdict. A single ` * ` can end a decision on its own.
- When emitting, never escalate past ` !!! `, and prefer a weight when precision
  matters.

Writing a parser? The ABNF grammar, the tree-building algorithm, indent
comparison, test vectors and a reference regular expression are in the
[Internet-Draft](RFC/draft-shah-plusminusbang-00.md). This file is the notation;
that one is the interchange format.

## Rules of thumb

- Be specific. "Cuts cost 30% ($45k/yr)" beats "saves money".
- Deal-breakers at the top. Readers scan down and stop.
- Don't use every symbol every time. Over-symbolising is noise.
- Four levels of nesting usually means you are looping, not reasoning.
- Label what you don't know (` ? ~ ! `) instead of inventing a reason for it.

**The goal isn't perfect notation — it's better thinking. If a symbol doesn't
help, don't use it.**
