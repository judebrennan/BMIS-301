# User stories

## Requirements these stories cite

`discovery/requirements.md` doesn't hold these yet: it's still the schedule-planner skeleton (see Open
question 1 in [v1-spec.md](v1-spec.md)). Until that's resolved, the Must requirements behind the MVP are listed
here. None is backed by an interview yet, so each is marked `(unsupported)`.

| ID | The system shall... | Priority | Source |
|---|---|---|---|
| FR-1 | Let the treasurer record a member's dues payment from the member list | Must | (unsupported) |
| FR-2 | Show which members still owe dues for the current season | Must | (unsupported) |
| FR-3 | Keep recorded payments between visits, in the browser | Must | (unsupported) |

Every criterion below uses an EARS pattern (WHEN = event, WHILE = state, IF = something going wrong,
no keyword = always true) and can be checked with a yes or no. Each story has at least one IF or error
criterion.

### S1 (FR-1): Record a payment
As a **club treasurer**, I want **to mark a member as paid from the member list**
so that **I can see who still owes without opening a spreadsheet**.

Acceptance criteria:
- **AC1.** WHEN the treasurer enters an amount and confirms "Mark paid" on a member THE SYSTEM SHALL
  record today's date and the amount and show the member as Paid.
- **AC2.** WHEN the amount is empty or not a valid amount (a number greater than 0 with up to 2 decimals)
  THE SYSTEM SHALL keep the member unpaid and show "Enter an amount, like 25".
- **AC3.** WHILE the member is marked paid THE SYSTEM SHALL show "Paid on <date>" instead of the
  "Mark paid" button.
- **AC4.** THE SYSTEM SHALL show how many members still owe.

Changes on 2026-11-24 (approved in v1 planning, decisions D2 and D3 in [v1-tasks.md](v1-tasks.md)):
- AC1 now fires on confirming an entered amount, not on the first click, so it no longer conflicts with AC2.
- AC2 defines "valid amount".
- AC3 uses WHILE because "already paid" is a state, not an event.
- AC4 added so the story's benefit, "see who still owes", can be tested.

Going wrong: AC2.

### S2 (FR-2): See who still owes
As a **club treasurer**, I want **to filter the member list down to the members who still owe**
so that **I know who to chase without counting rows myself**.

Acceptance criteria:
- **AC1.** WHEN the treasurer opens the member list THE SYSTEM SHALL show every member, with the "All"
  filter selected.
- **AC2.** WHEN the treasurer selects "Still owe" THE SYSTEM SHALL show only members with no payment for
  the 2026-27 season.
- **AC3.** WHEN the treasurer selects "Paid" THE SYSTEM SHALL show only members with a payment for the
  2026-27 season.
- **AC4.** WHEN the treasurer saves a payment while "Still owe" is selected THE SYSTEM SHALL remove that
  member from the list and show "Saved: <name>, $<amount>, paid on <date>".
- **AC5.** IF the "Still owe" filter matches no members THE SYSTEM SHALL show "Everyone has paid for
  2026–27" instead of an empty table; IF any other filter matches no members THE SYSTEM SHALL show
  "No members in this view".
- **AC6.** IF there are no members at all THE SYSTEM SHALL show "No members yet" and no filter.

Going wrong: AC5, AC6.

Changes on 2026-12-01 (open question 7 in [v1-spec.md](v1-spec.md), approved with the v1 plan): AC5 now gives
an empty "Still owe" view its own message, taken from Mockup D (Decision 2 in
[decision.md](../design/decision.md)).

### S3 (FR-3): Keep payments between visits
As a **club treasurer**, I want **the payments I record to still be there when I come back**
so that **I don't have to re-enter them or keep a spreadsheet as a backup**.

Acceptance criteria:
- **AC1.** WHEN the treasurer reloads or reopens the app in the same browser THE SYSTEM SHALL show every
  payment saved before, with the same amount and date.
- **AC2.** WHEN the app is opened in a browser that has no saved data THE SYSTEM SHALL save the 14 sample
  members and 9 sample payments, and show "5 still owe".
- **AC3.** IF saving a payment fails THE SYSTEM SHALL keep the member Unpaid, keep the typed amount in the
  box, and show "Couldn't save, try again".
- **AC4.** IF saved data exists but can't be read THE SYSTEM SHALL show "Couldn't load your saved payments"
  and SHALL NOT replace the saved data with sample data.

Going wrong: AC3, AC4.
