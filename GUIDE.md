# PlusMinusBang User Guide

A practical guide to using PMB effectively for better thinking and decision-making.  
These are small things that take it to the next level. 

---

## Getting Started

### Your First PMB Document

Start simple. Pick a decision you're facing right now and write it down:

```pmb
legend: + pro    - con    ! alert (bang)    * hard constraints    ? question    ~ unsure    (none) plain point
spec: plusminusbang.com/pmb.md#symbols

Should I [your decision]?
+ [One reason for]
+ [Another reason for]
- [One reason against]
- [Another reason against]
! [What's critical to know]
```

That's it. You're using PMB.  
Use it whenever and wherever you need to remember your reasons for later or for others. 

### Start With Three Symbols

Don't try to use all seven symbols at once. Start with:
- ` + ` for things that support your decision
- ` - ` for things that oppose it
- ` ! ` for things to be careful about

Add the others (` ? * ~ `) only when you actually need them.

---

## Writing Effective PMB

### Be Specific

**Vague:** `+ Saves money`  
**Better:** `+ Reduces costs by 30% ($45k annually)`

**Vague:** `- Risky`  
**Better:** `- 40% chance of technical failure based on similar projects`

Specific points are easier to evaluate and harder to misunderstand.

### One Idea Per Line

If you're writing paragraphs, you're doing it wrong.

**Instead of:**
```pmb
+ This would be good because it saves money and also the team has experience with it and customers have been asking for it
```

**Break it down:**
```pmb
+ Saves money (30% cost reduction)
+ Team has prior experience
+ Customer demand is proven (40+ requests this quarter)
```

### Nest Your Thinking

When you write a point and immediately think "but..." or "however..." or "only if...", indent underneath it:

```pmb
- Implementation takes 6 months
  + But we can ship an MVP in 2 months
    ! Only if we cut features X and Y
      ? Are those features actually needed?
```

This shows how your thoughts connect, not just what they are.

### Put Important Things First

Your future self (and others) will scan from the top. Put your hard conditions and deal-breakers first:

```pmb
Should we acquire Company X? [2024-12-10]
! Must close by Q1 or we lose market opportunity
! Requires board approval (unlikely given last acquisition failure)
+ Adds $2M ARR
+ Strong technical team
- $15M acquisition cost
  + But 12-month payback period
```

The critical constraints are immediately visible. You can still keep scrolling further down for history.  
This also helps you rank which of your reasons carry more weight. 

---

## Using Extended Symbols

### When to Use ` ? ` (Question)

Use ` ? ` for things you don't know and need to find out:

```pmb
- Integration might be complex
  ? How many API endpoints need updating?
  ? What's the current system architecture?
```

**Don't use ` ? ` for:**
- Rhetorical questions ("? Isn't this obvious?")
- Soft opinions ("? I think this might work?")
- Things you could figure out by thinking harder

### When to Use ` * ` (Hard condition)

Use ` * ` for fixed conditions that nobody in the discussion can change:

```pmb
* Section 4.2 of the ToS prohibits commercial redistribution
* GDPR requires explicit consent; a cookie banner isn't sufficient
* Lease runs three years with no exit clause
* Licence must be issued before we can trade a single day
```

**Don't use ` * ` for:**
- Things that are merely important or urgent — that's ` ! `
- Deadlines you could renegotiate
- Constraints you set yourself and could unset

**The test:** could arguing change it? If yes, it's ` ! `. If no, it's ` * `.

` * ` is worth reserving. A document where everything is marked immovable tells
you nothing about what's actually immovable.

> **Changed in v1.1.** ` * ` previously meant *insight* — a reframe or "aha"
> moment. It now means hard conditions, matching the universal "*terms and
> conditions apply" reading. Reframes are written as neutral lines, or as ` ? `
> when they pose a better question. See [DECISIONS.md](DECISIONS.md) D1 and D3.

### Marking Something as Heavier

Two optional ways, if a line needs more force than the symbol alone gives it.

**Repeat the symbol**, up to three:

```pmb
! Worth watching
!! Worth watching closely
!!! Drop everything
```

Three is the ceiling. You won't need a rule to stop you — ten exclamation marks
is obviously unreadable and you'll see that yourself. The cap exists so machines
writing PMB don't escalate forever.

**Or write a weight**, 0 to 1, right after the symbol:

```
+0.8 Cuts delivery time in half
-0.3 Marginally more expensive
```

Weights are mostly for machines. Most people never write one, and there's no
reason you should. Use one or the other, never both — `!!0.9 x` isn't a
weighted line, it's text.

A weight is about its own line, measured against the line it responds to. It
doesn't combine with the weights above or below it, and nothing a tool
calculates later overwrites what you wrote. See [DECISIONS.md](DECISIONS.md) D6.

**Don't feel obliged to weight anything.** An unweighted line isn't a middling
line — it's a line where you haven't claimed anything about weight, which is
usually the honest position.

### When to Use ` ~ ` (Flux)

Use ` ~ ` for a doubt or a hunch you can't confirm or explain yet:

```pmb
~ Not sure if the team is fully on board with this direction
~ This partnership feels off somehow, can't articulate why
~ Moral dilemma: technically legal but feels ethically questionable
```

**Don't use ` ~ ` for:**
- Things you could easily verify (use ` ? ` instead)
- Decisions you're procrastinating on
- Every single thought (that defeats the purpose)

When your ` ~ ` gets validated, upgrade it to ` + ` ` - ` or ` ! `.

---

## Time Management

### Dating Your Reasoning

Date major decision points:

```pmb
Should we pivot the product? [2024-08-15]
+ Market feedback suggests new direction
- Would delay current roadmap by 4 months
! Runway: 8 months left

2024-09-01
Talked to 10 more customers – they don't want the pivot
Decision: Staying course, improving core product instead
```

This creates a timeline of how your thinking evolved.  
Alternatively, you can also put newest reasons at the top, unless it breaks your flow of thought, or seems unnatural to read in reverse.    
If you are [ranking thoughts](#put-important-things-first), keep the most important ones at the top, then newest first under them. 

### Don't Delete, Append

When you were wrong, don't erase it. Add what you learned:

**Bad:**
```pmb
+ This will definitely work
[removed embarrassing wrong prediction]
```

**Good:**
```pmb
+ This will definitely work [2024-06-01]

[2024-08-01]
! That assumption was completely wrong
+ Learned: I underestimated integration complexity by 3x
```

Your mistakes are very valuable data.

### Using [EXP] Tags

When you notice a pattern repeating, mark it `[EXP]`:

```pmb
[2024-10-15]
- Hired based on impressive interview performance
  ! They struggled with actual work–interview skills ≠ job skills
  [EXP] Third time this has happened – 2021, 2023, now
  Pattern: I need to add work samples to hiring process
```

Search for `[EXP]` before making similar decisions in the future.

---

## Avoiding Confabulation

Confabulation is when your brain fills gaps in reasoning with real-sounding explanations that aren't fully true. 
It's not lying–it's your mind trying to maintain a coherent story.

**Confabulation is turning a vibe into a fake reason.**

### When Confabulation Happens

You're at risk when:
- You don't fully know something but feel pressure to explain
- Your memory is incomplete but you "remember" details
- You've already decided and are backfilling justification
- You're mixing assumptions with facts
- You're overconfident without solid evidence

### How PMB Prevents Confabulation

The notation forces you to label uncertainty instead of papering over it (like putting wallpaper over damp patches or cracks). 

**Confabulation sounds like:**
- "I guess the reason is..."
- "Probably because..."
- "It must be that..."

**PMB makes you write:**
```pmb
? Why does this happen?
~ I have a hunch but not sure
! Assumption: X must be true (unverified)
```

### The Anti-Confabulation Checklist

**Before you write a "reason," ask:**

**Am I backfilling justification after deciding?**
```
Bad: I chose A, so let me list why A is good
Good: [2024-12-10] Listed reasons, chose A
      [2024-12-15] Chose A failed because X
      Learn: My initial reasoning missed Y
```

**Did I separate assumptions from facts?**
```
Confabulation: + This will save money
Clear thinking: ! Assumption: Usage stays above 60%
                  + If assumption holds, saves 30%
                  ? Need to verify historical usage
```

**Am I mixing vibes with evidence?**
```
Confabulation: - This feels wrong, so here's why...
Honest: ~ This feels off, not sure why
        ? What's causing this feeling?
        ? What would I need to see to trust it?
```

**Did I check for missing information?**
```
Confabulation: + Obviously this will work
Clear: + Early signs are positive
       ? Need: market research, technical feasibility study
       ! Don't have enough data yet
```

**Am I overconfident?**
```pmb
Ask yourself:
- What would change my mind?
- What evidence would contradict this?
- Which parts are assumptions vs facts?

Mark fragile assumptions with !
```

### When Revisiting Old Decisions

Don't rewrite history. Don't pretend you had reasons you didn't.

```pmb
! [UPDATE] 2024-12-15: My earlier assumption was wrong
What I learned: [specific lesson]
Pattern: [if this is recurring]
```

This prevents convincing yourself that you "knew all along."

---

## Common Patterns

### Decision Framework

```pmb
Should we [decision]? [date]
! Critical constraints
! Must-have requirements
+ Key benefits
  - Limitations of those benefits
- Key risks
  + Mitigations for those risks
? Open questions
Reframes or conclusions
Decision: [outcome and why]
```

### Research Notes

```pmb
Topic: [question you're investigating]
+ Evidence supporting
  ! Confidence level / source quality
- Evidence contradicting
  ! Confidence level / source quality
? Gaps in knowledge
Emerging patterns
~ Tentative conclusions
```

### Retrospective / Post-Mortem

```pmb
Project: [name] [date]
+ What worked
  Why it worked (if we know)
- What didn't work
  Why it failed (if we know)
  [EXP] if this is a recurring pattern
! Critical lessons
? Unanswered questions
Changes for next time
```

### Weekly Reflection

```pmb
Week of [date]
+ Wins
- Challenges
! What needs attention
? Open questions for next week
Patterns noticed
```

---

## Tips for Different Use Cases

### For Decisions

- Always date your decision points
- Include your actual choice and timeline
- Note what would change your mind
- Come back and add what you learned

### For Learning / Research

- Separate evidence (no markings) from interpretation (indent thoughts under evidence)
- Mark confidence levels on sources
- Use ` ? ` for research directions
- Use ` * ` only for fixed constraints in the source material

### For Team Collaboration

- Be specific so others can follow your reasoning
- Date all updates to show evolution
- Use ` ! ` for what others must be careful about, ` * ` for what nobody can change
- Link to relevant docs/data

### For Daily Notes

- Keep it simple–mostly just ` + - ! `
- Don't overthink symbol choice
- Focus on capturing thoughts, not perfection
- Review weekly to spot patterns

---

## What to Avoid

### Don't Over-Symbolize

If you're using all 7 symbols in every note, you're over-engineering. Most notes need only ` + - ! `.

### Don't Use PMB for Everything

Some things are better as:
- Plain prose (explanations, stories)
- Tables (comparisons with many dimensions)
- Diagrams (spatial relationships, flows)

PMB is for reasoning structure, not all writing.

### Don't Get Stuck in Analysis Paralysis

PMB helps you think clearly, but at some point you need to decide and act. If you're on your 4th level of nesting, you're probably overthinking.

```pmb
- Risk of failure
  + But we can mitigate with X
    - But X costs money
      + But we'll save money on Y
        - But Y has other dependencies
          + But those are solvable
            ! You're in a loop. Time to decide.
```

### Don't Treat It Like a Grading System

PMB isn't about "winning" arguments by having more ` + ` than ` - `. Sometimes one critical ` ! ` outweighs ten pros.

The pattern tells the story, not the count.

---

## Advanced Techniques

### Separating Perspectives

When you need to see multiple viewpoints:

```
Acquisition decision [2024-12-10]

  From CEO perspective:
  + Strategic fit with vision
  - Distracts from core business
  
  From CFO perspective:
  + Accretive to revenue
  - High integration costs
    ! Cash flow implications
  
  From CTO perspective:
  - Technical debt in acquired codebase
  + Strong engineering team
    ! Culture fit is critical
```

### Tracking Confidence

Add confidence markers to assumptions:

```pmb
! Assumption [HIGH CONFIDENCE]: Market grows 20% annually
! Assumption [MEDIUM CONFIDENCE]: Competitors won't react for 6 months
! Assumption [LOW CONFIDENCE]: Regulatory approval takes < 3 months
  ? This is pure guess, need expert opinion
```

### Linking Across Documents

Reference related reasoning:

```pmb
! Capacity concerns here
  See [2024-Q2-Infrastructure-Review] for details
  
- Team bandwidth issue
  Relates to [Hiring-Plan-2024]
  Ref: feedback from team leads
```



---

## Getting Help

- **Stuck on which symbol to use?** Start with ` + - ! ` and add others only when needed
- **Not sure if you're confabulating?** Ask: "Do I actually know this, or am I filling gaps?"
- **Analysis paralysis?** Set a timer. Decide after 15 minutes of PMB reasoning.
- **Want feedback?** Share your PMB notes in [GitHub Discussions](https://github.com/j333t/pmb/discussions)

---

## Remember

PMB is a tool for thinking, not a set of rules to follow perfectly.

- Use what helps
- Skip what doesn't
- Adapt to your needs
- Iterate as you learn

**The goal is better decisions, not perfect notation.**
