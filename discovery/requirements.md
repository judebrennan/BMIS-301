# Requirements: Schedule planner (working name)

> **Status: skeleton, no claims yet.** Every claim must cite an interview as `[I-<n>, Q<n>]`, e.g. `[I-2, Q3]`.
> Leave out anything you can't cite, or mark it `(unsupported)`.

## Problem statement
<One paragraph: who, what goes wrong, how often, what it costs them. Cite interviews.>

## Job to be done
When I'm ___, I want to ___, so I can ___.
<Use the interviewee's own words where possible. Cite.>

## Users and stakeholders
| Role | Who (initials or title) | What they need from the system |
|---|---|---|
| Primary user | | |
| Stakeholder (pays, approves, or is affected) | | |

**Not for:** <who this system is deliberately not designed for>

## Persona
<Name, role, context, goals, frustrations, current tools. One short paragraph. Build it only from interview evidence, and cite.>

## Current process (as-is)
1. <step> `[I-?, Q?]`

## Journey map
<!--
Template example (not about this project, delete when done):

```mermaid
journey
  title Club treasurer collecting dues
  section Before the meeting
    Export Venmo statement: 2: Treasurer
    Open last year's spreadsheet: 3: Treasurer
  section Matching payments
    Match each payment to a member: 1: Treasurer
    Message members who have not paid: 2: Treasurer
  section Reporting
    Send totals to the club president: 4: Treasurer, President
```

Format: "<step>: <score 1-5, 1 = most painful>: <actor>, <actor>"
Take steps from "Current process (as-is)" and base each score on interview evidence. Cite the sources in the list below.
-->
```mermaid
journey
  title <job being done today>
  section <stage 1>
    <step>: <score 1-5>: <actor>
  section <stage 2>
    <step>: <score 1-5>: <actor>
```
Score sources: <step → [I-?, Q?]>


## Functional requirements
| ID | The system shall... | Priority (Must / Should / Could / Won't) | Source |
|---|---|---|---|
| FR-1 | | Must | Interview 1 |

## Non-functional requirements
| ID | Category (usability, security, performance, privacy, cost) | Requirement | Source |
|---|---|---|---|
| NFR-1 | Privacy | | |

## Riskiest assumption
<The belief that, if false, makes the system pointless. How you will test it.>

## MVP scope
**In:** <the Must items only>
**Out:** <everything else, and why>
