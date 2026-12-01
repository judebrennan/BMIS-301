# Club Dues Tracker (working name) v1, spec

> **Status: approved for build, 2026-12-01** (S1–S3, design Decision 2). Replaces the 2026-11-24 approval,
> which covered S1 only. Tasks and progress: [v1-tasks.md](v1-tasks.md). Nothing here is backed by interview
> evidence yet (Open question 1).

## Intent
Club Dues Tracker is for a **club treasurer** who collects yearly dues from members. It does one job: the
treasurer records who has paid, directly from the member list, so they can see who still owes without
opening a spreadsheet, and the records are still there next time they open it.

Requirements: [discovery/requirements.md](../discovery/requirements.md). **Note:** that file is still the empty
skeleton for a *schedule planner*, with no interviews filled in. Until it's reconciled, the three Must
requirements behind this spec are listed at the top of [user-stories.md](user-stories.md), each marked
`(unsupported)`:

| ID | The system shall... | Priority | Story |
|---|---|---|---|
| FR-1 | Let the treasurer record a member's dues payment from the member list | Must | S1 |
| FR-2 | Show which members still owe dues for the current season | Must | S2 |
| FR-3 | Keep recorded payments between visits, in the browser | Must | S3 |

## Stories and acceptance criteria
Full text: [specs/user-stories.md](user-stories.md). Every criterion uses an EARS pattern and can be checked
with a yes or no. Criteria about something going wrong are marked ⚠.

**S1 (FR-1): Record a payment.** As a club treasurer, I want to mark a member as paid from the member list, so
that I can see who still owes without opening a spreadsheet.

| AC | Criterion |
|---|---|
| AC1 | WHEN the treasurer enters an amount and confirms "Mark paid" on a member THE SYSTEM SHALL record today's date and the amount and show the member as Paid. |
| AC2 ⚠ | WHEN the amount is empty or not a valid amount (a number greater than 0 with up to 2 decimals) THE SYSTEM SHALL keep the member unpaid and show "Enter an amount, like 25". |
| AC3 | WHILE the member is marked paid THE SYSTEM SHALL show "Paid on <date>" instead of the "Mark paid" button. |
| AC4 | THE SYSTEM SHALL show how many members still owe. |

**S2 (FR-2): See who still owes.** As a club treasurer, I want to filter the member list down to the members
who still owe, so that I know who to chase without counting rows myself.

| AC | Criterion |
|---|---|
| AC1 | WHEN the treasurer opens the member list THE SYSTEM SHALL show every member, with the "All" filter selected. |
| AC2 | WHEN the treasurer selects "Still owe" THE SYSTEM SHALL show only members with no payment for the 2026-27 season. |
| AC3 | WHEN the treasurer selects "Paid" THE SYSTEM SHALL show only members with a payment for the 2026-27 season. |
| AC4 | WHEN the treasurer saves a payment while "Still owe" is selected THE SYSTEM SHALL remove that member from the list and show "Saved: <name>, $<amount>, paid on <date>". |
| AC5 ⚠ | IF the "Still owe" filter matches no members THE SYSTEM SHALL show "Everyone has paid for 2026–27" instead of an empty table; IF any other filter matches no members THE SYSTEM SHALL show "No members in this view". |
| AC6 ⚠ | IF there are no members at all THE SYSTEM SHALL show "No members yet" and no filter. |

**S3 (FR-3): Keep payments between visits.** As a club treasurer, I want the payments I record to still be
there when I come back, so that I don't have to re-enter them or keep a spreadsheet as a backup.

| AC | Criterion |
|---|---|
| AC1 | WHEN the treasurer reloads or reopens the app in the same browser THE SYSTEM SHALL show every payment saved before, with the same amount and date. |
| AC2 | WHEN the app is opened in a browser that has no saved data THE SYSTEM SHALL save the 14 sample members and 9 sample payments, and show "5 still owe". |
| AC3 ⚠ | IF saving a payment fails THE SYSTEM SHALL keep the member Unpaid, keep the typed amount in the box, and show "Couldn't save, try again". |
| AC4 ⚠ | IF saved data exists but can't be read THE SYSTEM SHALL show "Couldn't load your saved payments" and SHALL NOT replace the saved data with sample data. |

## Screens and flow
- **Flow:** [design/flow.md](../design/flow.md). It's a swimlane diagram with a lane for the **Treasurer** and
  one for the **App**, and it shows all 9 decision points. These include loading saved data (first visit, data
  that can't be read), the empty list, the empty filter, already paid, Cancel, an invalid amount, a failed
  save, and the row leaving the Still owe view after saving.
- **Chosen mockup:** [A: desktop table, inline entry](../design/mockups/a-table-inline.html), with changes from
  two design decisions in [design/decision.md](../design/decision.md):
  - *Decision 1 (2026-11-24):*
    - The filter shows only matching members, and defaults to **All**.
    - Below 640px wide, Type moves under the name, so "Mark paid" stays visible.
    - The amount box is pre-filled with the member's usual dues (from B).
    - A "Saved: <name>, $<amount>, paid on <date>" line appears after saving (from C, without Undo).
  - *Decision 2 (2026-12-01):*
    - The header gets a **progress bar**: "9 of 14 paid · $205 collected · $105 to go" (from
      [D](../design/mockups/d-two-column-board.html)).
    - When Still owe is selected and nobody owes, show **"Everyone has paid for 2026–27"** (from D, S2-AC5).
  - *Build plan (2026-12-01):* only **one row** can be in edit mode at a time. Opening Mark paid on another
    row closes the first without saving, so it's always clear which member Save applies to.
- **One screen:** the member list. There's no navigation in v1.

## Data
For v1, data is stored in the browser (`localStorage`, the browser's built-in storage for small amounts of
data). A real database comes in Lab 6. Nothing new is stored for S2 or S3: the filter, the counts and the
progress bar are all worked out from the records below.

**Member**
| Field | Type | Notes |
|---|---|---|
| id | string | Generated |
| name | string | Required |
| membershipType | `"standard"` \| `"student"` | Shown in the Type column |
| usualDues | number | $25 standard, $15 student; used to pre-fill the amount |

**Payment**
| Field | Type | Notes |
|---|---|---|
| id | string | Generated |
| memberId | string | References Member |
| amount | number | In dollars, > 0, up to 2 decimals (S1-AC2) |
| paidOn | date (ISO `YYYY-MM-DD`) | Today's date when saved (S1-AC1). Displayed as "Nov 24, 2026" |
| season | string | Always `"2026-27"` in v1 |

- A member is **Paid** when a Payment exists for them in the current season; otherwise **Unpaid**. Paid status
  is worked out from Payment records, not stored on Member.
- **Collected** is the sum of this season's Payment amounts. **To go** is the sum of usualDues for Unpaid
  members.
- **Sample data:** the 14 Riverside Running Club members are saved to the browser only when it has **no saved
  data** (S3-AC2). Nine start with a payment, so the list opens at "9 paid, 5 still owe", with $205 collected
  and $105 to go.
- **Storage key:** everything is saved under one `localStorage` key, `dues-tracker`, as JSON
  `{ "members": [...], "payments": [...] }`. **Never rename the key or change what a field means:** it holds the
  only copy of the data. Add new fields instead.
- **Unreadable data is never overwritten** (S3-AC4). If the saved data exists but can't be read, the app shows
  the load error and doesn't write anything.

## Decisions already made
- **Stack:** Next.js (TypeScript) with Tailwind, deployed to Vercel as a new project with Root Directory `app`.
  This is the course stack.
- **Storage:** browser `localStorage` for v1, because the course adds a real database in Lab 6.
- **Tests:** Vitest. CLAUDE.md's definition of done requires `npm test` to pass.
- **Main screen:** Mockup A with changes (Decisions 1 and 2, [decision.md](../design/decision.md)). The list
  stays visible while recording a payment, matching S1's "from the member list", and A is the only mockup
  that meets every criterion in S1 to S3 as written.
- **S1 criteria:** rewritten as AC1 to AC4 (D2, [v1-tasks.md](v1-tasks.md)) to remove the conflict between the
  original criteria 1 and 2, and to make the story's benefit testable.
- **Valid amount:** a number > 0 with up to 2 decimals (D3). `$25`, `0`, `-5` and `abc` are rejected.
- **Members:** built-in sample data (D4), so v1 needs no "add member" story.
- **Season:** one fixed season, 2026–27 (D5, default).
- **S2 and S3 added (2026-12-01):** v1 needs a way to see who still owes and a guarantee that payments survive
  a reload. Without them, S1's benefit ("see who still owes without a spreadsheet") isn't delivered. Most of
  S2 and S3 was already in the flow and task plan (the filter, sample data, save failure). The new work is
  S2-AC5 (empty filter message) and S3-AC4 (unreadable data).
- **A load error stops the app** rather than offering to start over, because starting over would erase the
  real payments (S3-AC4, Nielsen #9 check in Decision 2).
- **Git:** commit straight to `main`.

## Considered and rejected
Full reasoning in [design/decision.md](../design/decision.md).
- **Mockup B (phone list + panel):** the panel covers the list, and S1 says "from the member list". Kept from
  B: show usual dues and pre-fill the amount.
- **Mockup C (one at a time):** Skip and Undo go beyond S1, and it takes the most effort to build. Kept from
  C: the "Saved: …" confirmation line, without Undo.
- **Mockup D as the whole screen (two-column board):** it has no All / Still owe / Paid filter (S2-AC1 to
  AC3), and the columns get long beyond about 40 members. Kept from D: the progress bar and the
  "Everyone has paid" message.
- **Mockup E (quick-entry bar):** payments are recorded from a search box, not from the member list, which
  breaks S1's wording.
- **Mockup F (phone checklist, batch save):** saving several payments at once needs new criteria, and one bad
  amount blocks the whole batch.
- **CSV import for the empty state:** dropped from the flow because no story covers it. Sample data replaces it.
- **Storing a "paid" flag on Member:** rejected in favor of working it out from Payments, so a new season
  starts everyone as Unpaid without a reset step.
- **"Start over with sample data" after a load error:** rejected because it would erase real payments.

## Out of scope for v1
`requirements.md` has no MVP scope yet, so this list comes from the approved plan and the design decisions:
- Importing members from CSV, or adding and editing members
- Undoing or editing a saved payment (fails Nielsen #3; see Decision 1 in [decision.md](../design/decision.md))
- Recording several payments in one save (Mockup F)
- Partial payments
- Matching payments against Venmo or bank statements
- Reminders to members who haven't paid
- Recovering from unreadable saved data (Open question 6)
- Sign-in, multiple treasurers, Supabase (Lab 6)
- More than one season

## Open questions
1. **Is this project the club treasurer dues tracker or the schedule planner in `requirements.md`?** Which
   interviews back it? *(Blocks the evidence, not the build.)*
2. Where does the treasurer actually record payments: at a laptop, on a phone at events, or from a statement?
   The answer could overturn the Mockup A decision. Phone at events points to B or F; a statement points to C or E.
3. Does the treasurer need to undo or edit a payment? v1 says no; that's the main usability risk.
4. Are partial payments real?
5. ~~What are S2 and S3?~~ Answered 2026-12-01: see Stories above.
6. What should the treasurer be able to do after a load error? For example, download a copy of the saved data
   so nothing is lost. This needs a new S3 criterion.
7. ~~Approve changing S2-AC5?~~ Answered 2026-12-01: yes. An empty Still owe view shows "Everyone has paid
   for 2026–27".

**Answered:** which mockup (A with changes, Decisions 1 and 2); how members get into the list (sample data, D4);
dues period (2026–27, D5); date format ("Nov 24, 2026", from Mockup A); different dues amounts (yes: standard
$25, student $15); S2 and S3 (2026-12-01).
