# Design decisions: main screen for v1

## Decision 2: keep Mockup A, add two parts of D

**Date:** 2026-12-01
**Decision:** Keep **Mockup A** (Decision 1, below) as the main screen. Add two parts of **Mockup D**: its
progress bar, and its "Everyone has paid" message for an empty Still owe view. **E** and **F** are rejected
for v1.
**Inputs:** stories [S1–S3](../specs/user-stories.md), the swimlane [flow](flow.md), and mockups
[D](mockups/d-two-column-board.html), [E](mockups/e-quick-entry-bar.html) and
[F](mockups/f-checklist-batch.html), opened in a browser on 2026-12-01. The student made the choice.

### What I compared

| | A: table (current) | D: two-column board | E: quick-entry bar | F: phone checklist |
|---|---|---|---|---|
| S1 "from the member list" | Yes | Yes | **No**: payments are recorded from a search box | Yes |
| S2 filter: All / Still owe / Paid (AC1–AC3) | Yes | **No**: both groups always shown, no filter | Partly: two fixed lists | **No**: sections, no filter |
| S2-AC5/AC6 empty states | Needs messages added | "Everyone has paid" message | Not shown | "Everyone has paid" screen |
| S3-AC3 save failure, amount kept | Not mocked | Shown on the card | Not shown | All or nothing for the batch: needs a new criterion |
| Shows progress toward the total | Counts only | **Bar plus "$105 to go"** | Counts only | Running total of ticked amounts |
| Story changes needed | None | Add a filter, or reword S2 | Reword S1 | New batch criteria for S1 and S3 |

### Why A plus parts of D

1. **A is still the only mockup that meets every criterion as written.** D drops the filter that S2-AC1 to AC3
   require. E records payments outside the member list, against S1. F's batch save would need new
   criteria for saving several payments, including what happens when one of them fails.
2. **D's progress bar improves what A shows without changing how it works.** A shows "9 paid, 5 still owe" as
   numbers. A filled bar with "$105 to go" makes progress readable at a glance, and it supports S1's
   benefit, "see who still owes".
3. **D's "Everyone has paid for 2026–27" is clearer than a generic empty message.** When the treasurer
   records the last unpaid member while Still owe is selected (the loop at the bottom of the flow), they
   should see that the job is finished, not "No members in this view", which reads like a problem.

### Parts taken from D

| Part | Where it goes in A | Story impact |
|---|---|---|
| Progress bar: "9 of 14 paid · $205 collected · $105 to go" | Header, next to the counts | None: it's display only, worked out from the same payments as S1-AC4. Optional: add a criterion so it gets tested |
| "Everyone has paid for 2026–27" | The table area, when Still owe is selected and nobody owes | **S2-AC5 needs a small change:** it currently requires "No members in this view" for every empty filter. Proposed wording: "IF the Still owe filter matches no members THE SYSTEM SHALL show 'Everyone has paid for 2026–27'." The generic message stays for the Paid filter. Not edited yet; waiting for approval |

### Rejected, and what would change that

- **D as the whole screen:** no filter (S2), and two columns get long beyond about 40 members. Revisit it if
  interviews show the treasurer never filters.
- **E:** it breaks S1's wording. Revisit it if interviews show payments arrive one at a time, by Venmo or
  bank alert, and the treasurer already knows the name.
- **F:** it needs batch-save criteria, and an error in one payment blocks the whole batch. Revisit it if
  interviews show the treasurer collects in person at runs or meetings (the same trigger as Mockup B
  in Decision 1).

### Check against Nielsen's heuristics

#### #1 Visibility of system status
*The system should always keep users informed about what is going on, through appropriate feedback within
reasonable time.*

| Check | A alone | A + D parts |
|---|---|---|
| Can the treasurer see how far along collection is? | ⚠️ Counts only: "9 paid, 5 still owe" | ✅ The bar and "$105 to go" show progress and money left to collect |
| Does the screen confirm a save? | ✅ "Saved: … paid on …" line (Decision 1) | ✅ Same |
| Is a finished job clearly finished? | ❌ An empty Still owe view shows a generic "No members in this view" | ✅ "Everyone has paid for 2026–27" |
| Does each member's state show? | ✅ Unpaid / Paid badges, "Paid on date" (S1-AC3) | ✅ Same |

**Result:** A alone passes two of four checks fully. With D's parts it passes all four.

#### #9 Help users recognize, diagnose, and recover from errors
*Error messages should be expressed in plain language (no error codes), precisely indicate the problem, and
constructively suggest a solution.*

| Error (flow) | Plain language? | Says what's wrong? | Suggests a fix? |
|---|---|---|---|
| Bad amount: "Enter an amount, like 25" (S1-AC2) | ✅ | ✅ The amount | ✅ Gives an example |
| Save failed: "Couldn't save, try again", amount kept (S3-AC3) | ✅ | ⚠️ Doesn't say why | ✅ Try again, nothing to retype |
| Load failed: "Couldn't load your saved payments" (S3-AC4) | ✅ | ⚠️ Doesn't say why | ❌ Gives the treasurer nothing to do |
| Empty filter: "No members in this view" (S2-AC5) | ✅ | ✅ | ⚠️ Doesn't point back to All |

**Result:** the amount error passes fully. **The load error fails** the "suggest a fix" part, because v1 gives
the treasurer no way out. That's deliberate: the only easy recovery, reloading the sample data, would
erase their real payments. It's logged as open question 6 below. A small fix for the empty filter would be
to add "Show all members" next to the message.

### Open questions from this decision
6. What should the treasurer be able to do after a load error? For example, show a "Download a copy of
   the saved data" link so nothing is lost. This needs a new S3 criterion.
7. ~~Approve the S2-AC5 wording change above?~~ Approved 2026-12-01, now in
   [user-stories.md](../specs/user-stories.md).

---

## Decision 1: Mockup A with parts of B and C

**Date:** 2026-11-24
**Decision:** Build **Mockup A** (desktop table, amount typed in the member's row), plus one part from B and one
from C, and two fixes found by viewing A in a browser.
**Inputs:** [S1](../specs/user-stories.md), [flow](flow.md), mockups [A](mockups/a-table-inline.html),
[B](mockups/b-mobile-sheet.html), [C](mockups/c-queue-focus.html), viewed in Chrome at 1100px and 390px wide.

### What I compared

| | A: table, inline entry | B: phone list + panel | C: one at a time |
|---|---|---|---|
| Shows who still owes (S1 benefit) | Count in header + filter | Count + progress bar, unpaid listed first | Queue in sidebar |
| Where the amount is entered | In the member's row | Panel over the list | Main panel, one member |
| Steps to record one payment | 3: Mark paid → type → Save | 3–4: Mark paid → pick or type → Mark paid | 2: type → Enter |
| Whole club visible while entering | Yes | No (the panel covers the list) | Partly (sidebar) |
| Fits S1 without new stories | Yes | Yes | No: Skip and Undo need new criteria |
| Build effort (tasks 8–10) | Lowest | Medium | Highest |

### Why A

1. **It matches the story's wording.** S1 says "mark a member as paid *from the member list*". A is the only
   mockup where the list stays on screen the whole time.
2. **It needs nothing outside S1.** C's Skip and Undo, and B's panel, each add behavior the story doesn't ask
   for. Undo is already listed as out of scope.
3. **It's the least risky to build first.** A table with one row in edit mode is the smallest change to the
   flowchart. If interviews later show the treasurer works on a phone, the logic from tasks 5–6 can be reused
   under a B-style layout.

### Parts taken from B and C

| From | Part | Why | Story impact |
|---|---|---|---|
| **B** | Show each member's usual dues ("Standard · $25") and **pre-fill the amount box** with it | Prevents typing errors: most payments are the standard amount, so the treasurer usually just checks and clicks Save | None. AC2 still applies if they clear the box or type something invalid |
| **C** | A **"Saved: Marcus Delgado, $25, paid on Nov 24, 2026"** confirmation line after Save (without the Undo link) | The member's row may disappear from the "Still owe" filter on save, so without a message it can look as if the member vanished | None. Undo stays out of scope |

### Fixes to A found by viewing it

1. **The filter contradicts itself.** "Still owe (5)" is selected, but Sam Whitfield and Carmen Ruiz (Paid) are
   still listed. **Fix:** the selected filter shows only matching members, and **All** is the default view.
2. **The action column disappears on a phone.** At 390px the Payment column, which holds the "Mark paid" button,
   is off the right edge. **Fix:** below 640px, hide the Type column and show it as small text under the name,
   so Member, Status and Payment fit.

### Check against Nielsen's heuristics

#### #1 Visibility of system status
*The system should always keep users informed about what is going on, through appropriate feedback within
reasonable time.*

| Check | A as mocked | After changes |
|---|---|---|
| Can the treasurer see how many still owe? | ✅ "5 Still owe" in the header (AC4) | ✅ Same |
| Is each member's state clear? | ✅ Unpaid / Paid badges; "Paid on Nov 18, 2026 · $25" (AC3) | ✅ Same |
| Does the screen confirm a save? | ❌ The row changes, but nothing says "saved", and in the "Still owe" filter the row just disappears | ✅ "Saved: … paid on …" line, taken from C |
| Does the filter match what's shown? | ❌ "Still owe" shows paid members | ✅ Fixed |

**Result:** A failed two of four checks as mocked. Both are fixed by the changes above.

#### #5 Error prevention
*Good error messages are important, but the best designs carefully prevent problems from occurring in the first
place.*

| Check | A as mocked | After changes |
|---|---|---|
| Is the most likely amount offered? | ❌ The box starts with whatever the treasurer types | ✅ Pre-filled with the member's usual dues, taken from B |
| Can the treasurer back out without saving? | ✅ Cancel on every editing row | ✅ Same |
| Is a bad amount stopped before saving? | ✅ "Enter an amount, like 25" (AC2) | ✅ Same |
| Can one click mark the wrong person paid? | ✅ No: "Mark paid" only opens the row, and Save is a second step (AC1) | ✅ Same |
| Is the paid date clear before saving? | ❌ Not shown while editing | ⚠️ Still not shown. It's always today (AC1), and the confirmation line shows it. Accepted for v1 |

**Result:** A passed three of five checks as mocked. The pre-filled amount fixes one, and the date gap is
accepted for v1.

#### Heuristic not met: #3 User control and freedom
Once saved, a payment can't be undone or edited in v1. This is deliberate (undo is out of scope), and it's the
main risk of this design. It's logged as an open question in [v1-spec.md](../specs/v1-spec.md).

### What would change this decision
If an interview shows the treasurer records payments **in person on a phone**, switch to B's layout. If they
work **from a bank or Venmo statement**, revisit C. Either way, tasks 5–6 (validation and storage) stay the same.
