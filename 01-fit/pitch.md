# Day-one pitch | Marlow

> Decision requested from Dana Ruiz: authorize discovery and a bounded pilot, not production deployment.

## 1. The problem or the use case

**Reduce median time from credit request to committee pack from 11 days to ≤5 days (≥54.5% reduction).** The desk handles 118 files per quarter, with 2.3 compliance returns per file on average.

| Return reason | Files in sample of 30 returned files |
|---|---:|
| Missing source document | 14 |
| Wrong legal entity in Vault | 9 |
| Unresolved Screen status | 6 |
| Undisclosed related-party use of proceeds | 5 |

Reasons overlap; their contribution to the 11 days is unknown.

**First use case:** prevent avoidable returns through evidence validation and source-linked memo preparation for one agreed slice of facility opens and increases. Credit approval, facility booking and disbursement are outside the pilot.

[Engagement letter](../marlow/engagement.md) · [Desk sample](../marlow/desk-sample.md)

## 2. How the work is done today (AS-IS)

Priya assembles the file from Ledger (facilities), Atlas (entity and relationship), Vault (documents), Screen (KYC and sanctions status) and Memo (committee paper). Elena reviews compliance; returned files require rework.

```mermaid
flowchart LR
    A(["T0: Credit request"]) --> B["Priya gathers evidence<br/>and drafts memo"]
    B --> C["Elena reviews<br/>compliance"]
    C --> D{"Return<br/>required?"}
    D -->|Yes| E["Priya corrects file"]
    E --> B
    D -->|No| F["Priya signs"]
    F --> G(["T1: Committee pack"])
    G -.-> H["Committee decides"]
    classDef boundary fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef rework fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef downstream fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A,G boundary
    class B,C,F human
    class D decision
    class E rework
    class H downstream
```

**T0 to T1: 11 days median.** This is a preliminary process map; actual sequence, queues and time per step require observation. The committee decision occurs beyond the measured boundary.

[Case overview](../marlow/README.md) · [Roles](../marlow/cast.md)

## 3. A rough system sketch (TO-BE)

**Design hypothesis:** move checks upstream. Use approved rules for deterministic validation and AI for evidence extraction and drafting, subject to discovery and access permissions.

```mermaid
flowchart LR
    A(["T0: Credit request"]) --> B["System reads<br/>permitted records"]
    B --> C["Validate evidence;<br/>draft memo with<br/>sources and gap flags"]
    C --> D["Priya reviews draft;<br/>Elena reviews compliance"]
    D --> E{"Ready for<br/>sign-off?"}
    E -->|No| F["Priya resolves gaps;<br/>Elena handles exceptions"]
    F --> B
    E -->|Yes| G["Priya signs<br/>and submits"]
    G --> H(["T1: Committee pack"])
    H -.-> I["Committee decides"]
    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef downstream fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A,B,C,H system
    class D,G human
    class E decision
    class F exception
    class I downstream
```

**T0 to T1: target ≤5 days median.** Blue: system or boundary. Orange: human. Purple: decision. Red: exception.

| Preventive check | Proposed control |
|---|---|
| Document completeness | Compare evidence against the applicable checklist |
| Legal entity | Match documents to authorized entity records |
| Screening | Flag unresolved status; never clear it automatically |
| Related-party disclosure | Flag missing disclosure or contradictory evidence |

**Output:** source-linked draft, missing evidence and exception flags. Unknown or inaccessible evidence must not pass a check. Priya signs the pack; Elena clears or escalates Screen. The committee approves credit, Ruth records its minute, and Sam books only after the minute exists. No AI approval, autonomous submission or system-of-record changes.

## 4. How we will know it works

| Acceptance gate | Evidence | Owner |
|---|---|---|
| Median ≤5 days | Request and committee-pack timestamps | Dana Ruiz |
| Zero returns for the four specified reasons within permitted checks | Compliance return log | Dana Ruiz, with Elena validating reasons |
| Independent operation | Two analysts run a file without the prototype builder; handover ≤4 pages | Sam Okonkwo |

The first two gates must pass on the same 15 consecutive files. Use comparable start/end definitions and do not cherry-pick completed cases. Track stage time, rework and missed flags to establish whether the intervention actually delivers the required six-day median reduction.

**Checkpoint:** 20 November 2026. **FDE exit:** 18 December 2026.

[Funding and handover conditions](../marlow/engagement.md)

## 5. What we don't know yet

| Priority | Open question | Decision it informs |
|---|---|---|
| P0 | Where do the 11 days go: manual work, waiting, handoffs or rework? Can the four checks realistically remove six days? | Whether this intervention can meet the target |
| P0 | Which case types follow different paths? What triggers each path, what documents and policies apply, and what are the exceptions? | Pilot scope and rules |
| P0 | What caused the recurring returns? What has already been tried, and why did it fail or succeed? | Fix the process, data or technology |
| P0 | Which systems and data may we read, and which actions or decisions require human approval? | Feasibility and control boundary |
| P1 | Which timestamps define T0/T1, are these calendar or business days, and how are unfinished cases and returns counted? | Comparable evaluation |

## 6. The ask

| Who | Week-one request |
|---|---|
| Dana, sponsor | Confirm the pilot slice, acceptance criteria and access to stakeholders. |
| Sam, operational owner | Provide representative historical files, stage timestamps, process variants, previous remediation records and two analysts. |
| Priya, user | Shadow the Harbor & Co file (CL-7781); document handoffs, workarounds and waiting time. |
| Elena, compliance | Provide current checklists, policies, access and approval boundaries; agree expert-reviewed test cases. |

**Week-one exit:** validated workflow, measured bottlenecks, agreed automation slice, permissions and evaluation plan. If the evidence does not support the five-day target, rescope before building.

**Product feedback:** investigate the wrong-entity pattern seen across nine relationship managers for a reusable platform control.

[Company priorities](../marlow/company-priorities.md)
