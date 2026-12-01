# Flow: Record a payment (S1)

Updated 2026-12-01 to match S1, S2 and S3 in [user-stories.md](../specs/user-stories.md). It adds loading
saved data (first visit, data that can't be read), the empty filter, keeping the amount after a failed save,
and what happens to the row in the "Still owe" filter after saving.

**How to read it:** this is a swimlane diagram, with one band (subgraph) for each role. The **Treasurer**
lane holds what the person does and decides. The **App** lane holds what the system checks, saves and
shows, including reading and writing browser storage. Rounded boxes are where the flow starts or stops;
diamonds are decisions, worded as yes/no questions; red boxes are error or empty states. Each box names
the criterion it comes from.

No other person takes part in S1. The club president doesn't appear in any story, so has no lane.

```mermaid
flowchart LR
  subgraph T[Treasurer]
    direction LR
    Start([Opens the app])
    PickFilter[Picks another filter]
    Find[Finds the member who paid]
    Click[Clicks Mark paid]
    Type[Checks the pre-filled amount<br/>or types a new one]
    Q6{Save or Cancel?}
  end

  subgraph A[App]
    direction LR
    Q1{Saved data in this browser?}
    Seed[Save 14 sample members and 9 payments<br/>S3-AC2]
    Q2{Can the saved data be read?}
    ErrLoad[Error: Couldn't load your saved payments<br/>Saved data is left untouched<br/>S3-AC4]
    EndLoad([Stop: treasurer can't record payments])
    Q3{Any members?}
    Empty[Empty state: No members yet, no filter<br/>S2-AC6]
    EndEmpty([Stop: nothing to record])
    List[Member list, filter set to All<br/>Header shows N still owe<br/>S1-AC4, S2-AC1]
    Q4{Does the selected filter match anyone?}
    NoMatch[Empty state: No members in this view<br/>S2-AC5]
    Q5{Is the member already paid?}
    PaidRow[Row shows 'Paid on date', no Mark paid button<br/>S1-AC3]
    EndPaid([Stop: nothing to do for this member])
    Box[Amount box opens in the row,<br/>pre-filled with usual dues]
    Q7{Is the amount a number above 0<br/>with up to 2 decimals?}
    ErrAmount[Error: Enter an amount, like 25<br/>Member stays Unpaid<br/>S1-AC2]
    Q8{Did the save work?}
    ErrSave[Error: Couldn't save, try again<br/>Member stays Unpaid, amount kept in the box<br/>S3-AC3]
    Saved[Member shows Paid on today's date<br/>Count drops by 1<br/>Saved: name, amount, paid on date<br/>S1-AC1, S2-AC4]
    Q9{Is the Still owe filter selected?}
    Remove[Row leaves the list<br/>S2-AC4]
    EndSaved([Done: row stays, now Paid])
  end

  Start --> Q1
  Q1 -- No: first visit --> Seed --> Q3
  Q1 -- Yes --> Q2
  Q2 -- No --> ErrLoad --> EndLoad
  Q2 -- Yes --> Q3
  Q3 -- No --> Empty --> EndEmpty
  Q3 -- Yes --> List --> Q4

  Q4 -- No --> NoMatch --> PickFilter --> Q4
  Q4 -- Yes --> Find --> Q5
  Q5 -- Yes --> PaidRow --> EndPaid
  Q5 -- No --> Click --> Box --> Type --> Q6

  Q6 -- Cancel --> List
  Q6 -- Save --> Q7
  Q7 -- No --> ErrAmount --> Type
  Q7 -- Yes --> Q8
  Q8 -- No --> ErrSave --> Type
  Q8 -- Yes --> Saved --> Q9
  Q9 -- No --> EndSaved
  Q9 -- Yes --> Remove --> Q4

  classDef bad fill:#fde8e8,stroke:#c0392b,color:#7b1d1d
  class ErrLoad,ErrAmount,ErrSave,Empty,NoMatch bad
```

## Every branch, and where it comes from

| Decision | Lane | Branches | Criteria |
|---|---|---|---|
| Saved data in this browser? | App | No → load sample data · Yes → read it | S3-AC2 |
| Can the saved data be read? | App | No → load error, stop · Yes → continue | S3-AC4 |
| Any members? | App | No → "No members yet" · Yes → list | S2-AC6, S2-AC1 |
| Does the selected filter match anyone? | App | No → "No members in this view", treasurer picks another filter · Yes → rows | S2-AC5, S2-AC2, S2-AC3 |
| Is the member already paid? | App | Yes → "Paid on date", no button · No → Mark paid | S1-AC3 |
| Save or Cancel? | Treasurer | Cancel → back to list, nothing saved · Save → check amount | Flow (Cancel) |
| Is the amount valid? | App | No → amount error, treasurer fixes it · Yes → save | S1-AC2, D3 |
| Did the save work? | App | No → save error, amount kept, treasurer tries again · Yes → Paid | S3-AC3, S1-AC1 |
| Is the Still owe filter selected? | App | Yes → row leaves, filter checked again · No → row stays | S2-AC4 |

Each error the treasurer can recover from goes back to the **Treasurer** lane, because the app can only
report the problem and the person has to act on it: pick another filter, fix the amount, or press Save
again. The load error and the empty list stop inside the **App** lane, because v1 gives the treasurer
nothing to do in either case.

The loop from "Row leaves the list" back to the filter check covers recording the **last** unpaid member while
"Still owe" is selected. The filter then matches nobody, so the treasurer sees "No members in this view"
instead of a blank table.

## Previous version (2026-11-24, v1 planning)

```mermaid
flowchart TD
  A[Treasurer opens member list] --> B{Any members?}
  B -- No --> C[Empty state: No members yet]
  B -- Yes --> D[List shows Paid and Unpaid, with N still owe]
  D --> K{Member already paid?}
  K -- Yes --> L[Row shows 'Paid on date', no button]
  K -- No --> E[Click Mark paid]
  E --> F[Enter amount in the row]
  F -- Cancel --> D
  F --> G{Number > 0, up to 2 decimals?}
  G -- No --> H[Error: Enter an amount, like 25] --> F
  G -- Yes --> I[Save today's date and amount]
  I -- Fails --> M[Error: Couldn't save, try again] --> F
  I -- Saved --> D
```

## First version (from S1 drafting)

```mermaid
flowchart TD
  A[Treasurer opens member list] --> B{Any members?}
  B -- No --> C[Empty state: Import members from CSV]
  B -- Yes --> D[List shows Paid and Unpaid]
  D --> E[Click Mark paid]
  E --> F[Enter amount]
  F --> G{Valid amount?}
  G -- No --> H[Error: Enter an amount, like 25] --> F
  G -- Yes --> I[Save payment] --> J[Member shows Paid on date]
```
