# v1 task plan: Club Dues Tracker

> **Status: approved 2026-12-01.** Replaces the 2026-11-24 plan, which covered S1 only. Build one task at a time.
> After each task: run `npm test` in `app/`, check the task in the browser (`npm run dev`), tick it below, and
> commit to `main`.
> Source: [v1-spec.md](v1-spec.md), [user-stories.md](user-stories.md), [flow.md](../design/flow.md),
> [decision.md](../design/decision.md), [mockups](../design/mockups/).

## Decisions

| # | Decision | Answer |
|---|---|---|
| D1 | Main screen | **Mockup A** ([a-table-inline.html](../design/mockups/a-table-inline.html)), with Decision 1 changes |
| D2 | S1 criteria fixes | **Accepted** (in [user-stories.md](user-stories.md)) |
| D3 | Valid amount | **A number > 0 with up to 2 decimals**, e.g. `25`, `15.50`. Not `$25`, `0`, `-5`, `abc` |
| D4 | Where members come from | **Built-in sample members**, saved to the browser only when it has no saved data |
| D5 | Dues season | **One fixed season, 2026–27** |
| D6 | Parts of Mockup D | **Progress bar** and **"Everyone has paid for 2026–27"** (Decision 2) |
| D7 | S2-AC5 wording | **Approved 2026-12-01**: an empty Still owe view shows "Everyone has paid for 2026–27" |
| D8 | Rows in edit mode | **One at a time.** Opening another row closes the first without saving |
| D9 | Storage key | **`dues-tracker`**, never renamed: it holds the only copy of the data |
| — | Code layout | Logic as plain functions in `app/lib/` (tested with Vitest); one client page in `app/app/page.tsx` |
| — | Git | Commit straight to `main` |

## Checklist

All 14 acceptance criteria are covered: S1 AC1–AC4, S2 AC1–AC6, S3 AC1–AC4. About 7 hours in total.

### Setup
- [ ] **1. Install tools (20 min). Student does this.** Node.js LTS (from nodejs.org) and git
  (`xcode-select --install`). Connect this folder to `judebrennan/jbrennan4-systems` on `main`.
  *Definition of done.* Check: `node -v` and `git status` work.
- [ ] **2. Create the Next.js app in `app/` (15 min).** TypeScript, Tailwind, App Router. *Spec: stack.*
  Check: `npm run dev` shows the starter page.
- [ ] **3. Add Vitest and Testing Library (20 min).** *Definition of done.*
  Check: `npm test` shows 1 passing test.

### Logic first, test first (`app/lib/`)
- [ ] **4. Types and sample data (15 min).** `Member`, `Payment`, 14 Riverside Running Club members and 9 payments.
  *S3-AC2.* Check: tests show 14 members, 9 payments, $205.
- [ ] **5. `validateAmount()` (15 min).** *S1-AC2, D3.*
  Check: tests reject `""`, `abc`, `0`, `-5`, `$25`, `25.555` and accept `25`, `15.50`.
- [ ] **6. `todayISO()` and `formatDate()` (15 min).** Local date, not UTC, so an 11 pm payment isn't dated
  tomorrow. *S1-AC1, S1-AC3.* Check: test `2026-11-24` → "Nov 24, 2026".
- [ ] **7. Status helpers (25 min).** `isPaid`, `unpaidCount`, `collected`, `toGo`, `filterMembers`.
  *S1-AC3, S1-AC4, S2-AC2, S2-AC3, D6.* Check: tests on sample data give 9 paid, 5 owe, $205, $105 to go.
- [ ] **8. Storage (30 min).** `loadData()` returns empty, ok or unreadable. It seeds only when empty, and writes
  nothing when unreadable. *S3-AC1, S3-AC2, S3-AC4, D9.* Check: tests with a fake storage, where garbage
  text gives the error and is left in place.
- [ ] **9. `recordPayment()` (20 min).** A valid amount adds a payment; an invalid amount or a failed save
  changes nothing. *S1-AC1, S1-AC2, S3-AC3.* Check: tests, including a storage that throws.

### Screen (Mockup A + D parts)
- [ ] **10. Page shell (25 min).** Loads on open, with a load error screen and a "No members yet" screen.
  *S3-AC4, S2-AC6.* Check: garbage in `localStorage` shows the error, and the data isn't overwritten.
- [ ] **11. Header and progress bar (20 min).** "9 of 14 paid · $205 collected · $105 to go".
  *S1-AC4, D6.* Check: it matches Mockup D on a fresh visit.
- [ ] **12. Member table (30 min).** Badges and "Paid on date · $amount". Below 640px, Type moves under the name.
  *S1-AC3.* Check: paid rows have no button, and at 390px "Mark paid" is visible.
- [ ] **13. Filter (25 min).** All / Still owe / Paid, defaulting to All, showing only matching members, with the
  empty messages. *S2-AC1, S2-AC2, S2-AC3, S2-AC5, D7.* Check: "Still owe" shows no paid members.
- [ ] **14. Inline entry (25 min).** Mark paid opens `$ [usual dues] Save Cancel`, one row at a time, and Cancel
  restores the row. *S1-AC1 (start of it), flow: Cancel, D8.* Check: a student shows $15, and Cancel changes
  nothing.
- [ ] **15. Save (30 min).** The row turns Paid, the "Saved: …" line appears, and the row leaves when Still owe is
  selected. A bad amount shows its message; a failed save keeps the typed amount.
  *S1-AC1, S1-AC2, S2-AC4, S3-AC3.* Check: save Marcus → 4 still owe; `abc` → the error.
- [ ] **16. Survives a reload (10 min).** *S3-AC1.* Check: record, refresh, still paid with the same date and amount.

### Finish
- [ ] **17. Phone width and keyboard (20 min).** Tab, Enter to save, Esc to cancel. *Usability.*
  Check: the full flow at 375px with no mouse.
- [ ] **18. Acceptance walk-through (30 min).** Record pass or fail for all 14 criteria in `v1-spec.md`. *S1–S3.*
- [ ] **19. Deploy (25 min).** A new Vercel project with Root Directory `app`, and the URL in `README.md`.
  *Spec: Vercel.* Check: the live link works on a phone.

## Not in this plan
Supabase (Lab 6), CSV import, adding or editing members, partial payments, undo or edit, batch save (Mockup F),
reminders, sign-in, recovering from unreadable data (Open question 6).
