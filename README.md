# /tldr: a Claude Code and Codex skill that re-tells the last reply big picture first

Your agent did the work, and the answer is buried in row 11 of a 9-column table. Type `/tldr`.
The agent re-tells the same reply top-down: where we are, what we learned, what changes, and what it
needs from you. Then it points back to the details instead of repeating them.

## Install

### Claude Code (plugin)

In Claude Code:

```
/plugin marketplace add dennislysenko/claude-tldr
/plugin install tldr@claude-tldr
```

On Claude Code 2.1.275 or later, one line does both: `/plugin install tldr --marketplace dennislysenko/claude-tldr`.

As a plugin, the skill is namespaced: type `/tldr:tldr`, or just say "tldr" or "zoom out".

### Claude Code (plain skill, for a bare `/tldr`)

```bash
mkdir -p ~/.claude/skills/tldr && curl -fsSL https://raw.githubusercontent.com/dennislysenko/claude-tldr/main/skills/tldr/SKILL.md -o ~/.claude/skills/tldr/SKILL.md
```

For one project only, put it in `.claude/skills/tldr/` inside that repo instead. Start a new
session so Claude Code picks it up.

### Codex

```bash
codex plugin marketplace add dennislysenko/claude-tldr
codex plugin add tldr@claude-tldr
```

Or copy the skill by hand:

```bash
mkdir -p ~/.codex/skills/tldr && curl -fsSL https://raw.githubusercontent.com/dennislysenko/claude-tldr/main/skills/tldr/SKILL.md -o ~/.codex/skills/tldr/SKILL.md
```

## Usage

After any reply that left you lost in the details:

```
/tldr
```

Plain language works too. The agent loads the skill when you say things like "zoom out", "what's the
big picture here", "walk me through this from the high level first", or "I'm lost in the details".

It doesn't redo the work or fetch anything new. It re-tells what was already said, in this order,
and skips any part that has nothing to say:

1. **Where we are:** the goal, and what this update means for it.
2. **What we learned:** up to three plain-language conclusions.
3. **What changes:** the decision this points to: stop, keep, start.
4. **What I need from you:** a direct question, if anything is waiting on you.
5. **Details:** a pointer to where the specifics are ("the table above").

No tables, no undefined acronyms, conclusion before method. If the original reply missed a
strategic point or got one wrong, the TLDR says so.

## Example

**The reply you got** (correct, thorough, and you still don't know what to do):

> Pulled 14 days of Search Ads data for the 7 keywords across US, GB, DE, BR, IN, ID. Results by
> keyword × country (CPT = cost per tap, ROAS = revenue ÷ spend):
>
> | Keyword | Country | CPT | Taps | Installs | Trials | Payers | Spend | Revenue | ROAS |
> |---|---|---|---|---|---|---|---|---|---|
> | puzzle game | US | $1.67 | 3,460 | 904 | 211 | 58 | $5,778 | $4,120 | 71% |
> | puzzle game | IN | $0.42 | 5,210 | 312 | 64 | 7 | $2,188 | $245 | 11% |
> | brain game | US | $1.59 | 2,950 | 811 | 190 | 49 | $4,690 | $3,480 | 74% |
> | brain game | IN | $0.38 | 4,980 | 264 | 51 | 6 | $1,892 | $210 | 11% |
> | daily logic puzzle | IN | $0.21 | 610 | 140 | 38 | 9 | $128 | $315 | 246% |
> | nonogram offline | IN | $0.19 | 540 | 122 | 31 | 7 | $103 | $245 | 238% |
> | … 8 more rows … | | | | | | | | | |
>
> Notes: IN install rate is low (6% vs 26% US), likely because the screenshots aren't localized.
> Trial-to-paid in GB was 19% on a small sample, so treat it with caution. DE CPT rose 22%
> week over week after a competitor started bidding on "brain game". Raw export is in
> `reports/asa-14d.csv`. I could also try lowering IN bids by 40% to see whether volume holds…

**After `/tldr`:**

> **Where we are:** we're looking for keyword/country pairs that pay back. This round says the
> broad keywords don't, in any market, at current conversion.
>
> **What we learned:** India loses money on the broad keywords (about 11 cents back per dollar),
> but two long-tail India keywords make about $2.40 per dollar. US and GB are closer but still
> under water.
>
> **What changes:** keep the two long-tail India keywords, pause everything else.
>
> **Need from you:** OK to pause the other 12 rows today? (Full table above, raw export in
> `reports/asa-14d.csv`.)

## License

MIT. See [LICENSE](LICENSE).
