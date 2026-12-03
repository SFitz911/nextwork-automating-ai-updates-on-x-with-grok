# Review

**What I tested:** topic filtering, an honest status label per claim, and a reusable daily prompt.

**What worked**
- It dropped the off-topic sports post.
- It labelled the 3B-model claim "single source" and gave sensible things to check (method, test set, other reviews).
- It picked up that the Ohio district claim had a press release behind it.

**What didn't**
- The rumour post (@randomacct) disappeared entirely, so the "rumour" label was never used.
- It still called the district claim "single source" even though it named the press release as the origin.
- The morning prompt it wrote has no word limit, although I asked for answers under 150 words.

**Verdict:** partial. It filters well but misses the case that matters most: flagging a rumour.
