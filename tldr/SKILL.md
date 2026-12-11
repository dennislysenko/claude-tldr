---
name: tldr
description: Re-explain the previous reply top-down, starting from the strategic picture before any detail. Use when the user types /tldr or says things like "walk me through this from the high level first", "zoom out", "what's the big picture here", or "I'm lost in the details".
---

# TLDR: walk me through it top-down

The user got a reply (usually your last message) that was correct but started in the details: tables,
keyword rows, file paths, numbers. They want the same content re-told from the top down so they can
see where it fits before reading the specifics.

Don't redo the work, re-fetch data, or add new analysis. Re-explain what was already said.
If the earlier reply skipped a strategic point or got one wrong, say so plainly. Don't paper over it.

## Shape

Write it in this order, and stop as soon as each part is answered:

1. **Where we are.** One or two sentences: the goal we're working toward and what this update
   means for it. Example: "We're looking for keyword/country pairs that pay back. This round says
   English markets don't, at current conversion."
2. **What we learned.** At most three bullets, the conclusions only, in plain language. Use a
   number only when the conclusion depends on it, and round it ("about $300 per payer, vs ~$35
   earned").
3. **What it means / what changes.** The decision this points to, and what we stop, keep or start.
4. **What I need from you.** Any decision or action waiting on the user, as a direct question.
   Leave this out if there's nothing.
5. **Details, if you want them.** A short pointer to where the specifics are: "the table above",
   the file path, the artifact link. Don't repeat the details.

## Rules

- Stay well under the length of the original. If the original was short, a TLDR of 3–5 lines is right.
- No tables. Use headers only if the original covered several separate topics. Then use one short
  section per topic, each in the shape above.
- Define a term or acronym from the original (CPT, ROAS, break-even bid) the first time you use it,
  or replace it with plain words.
- Lead with the conclusion, not the method. "India loses money on the broad keyword but makes money
  on two long-tail keywords" comes before how that was measured.
- If the original had several recommendations, rank them and say which one matters most.
