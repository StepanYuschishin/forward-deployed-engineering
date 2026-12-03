# Day-one pitch

> Module 1: Choose the Right Client and Pitch the Plan
> Marlow commercial onboarding | First meeting with Dana Ruiz | 16 October 2026 (case date)

## 1. The problem or the use case

**Executive proposition:** reduce the time from a commercial credit facility request to a committee-ready pack from a median of 11 days to 5 days or less. Start with one pilot slice of facility opens and increases, preventing avoidable compliance rework rather than automating credit decisions.

| Measure | AS-IS | TO-BE acceptance target |
|---|---:|---:|
| Request-to-committee-pack median cycle time | 11 days | ≤5 days |
| Reduction in median cycle time | Baseline | ≥6 days (≥54.5%) |
| Mean compliance returns per file, all reasons | 2.3 | Diagnostic metric |
| Returns for four specified reasons within permitted pilot checks | Recurring | 0 across 15 consecutive files |
| Desk volume | 118 files per quarter (about 40/month) | One pilot slice |

The 11-day baseline is a median, not a mean. The target ends at the committee pack, not committee approval, booking or disbursement. Preventing the four return reasons is our value hypothesis, not proof that six days can be removed.

Sources: [Engagement letter](../marlow/engagement.md), [Desk sample](../marlow/desk-sample.md).

## 2. How the work is done today

Priya Shah assembles and signs the credit memo using five systems; Elena Voss reviews compliance and clears or escalates Screen. Returned files require rework. The committee decides, Ruth Pell records its minute, and Sam Okonkwo books an approved facility in Ledger only after the minute exists.

### AS-IS | Current workflow

```mermaid
flowchart LR
    A(["T0: Credit request"]) --> B["Priya gathers records<br/>and drafts memo"]
    B --> C["Elena reviews<br/>compliance"]
    C --> D{"File returned<br/>for corrections?"}
    D -->|Yes| E["Priya resolves gaps<br/>and reworks file"]
    E --> B
    D -->|No| F["Priya signs<br/>committee pack"]
    F --> G(["T1: Committee pack"])
    G -.-> H["Committee decides"]

    classDef boundary fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef rework fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef downstream fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A,G boundary
    class B,C,F human
    class D decision
    class E rework
    class H downstream
```

**Measured boundary: T0 to T1, median 11 days.** This is a high-level reconstruction from the dossier, not an observed or timed process map. Exact handoffs, queues and timestamps must be confirmed. Committee decision and subsequent booking are outside this KPI.

<details>
<summary><strong>Supporting evidence: systems and return reasons</strong></summary>

| System | Information held |
|---|---|
| Ledger | Facilities, balances and covenants |
| Atlas | Relationship, legal entity, owner and meetings |
| Vault | Source documents |
| Screen | Sanctions and KYC status, operated by Northline |
| Memo | Draft committee paper and committee minute |

| Return reason | Files in sample of 30 returned files | Proposed preventive control |
|---|---:|---|
| Missing source document | 14 | Compare available evidence with the applicable checklist; flag omissions |
| Vault document under wrong legal entity | 9 | Compare document entity with authorized relationship records; flag mismatches |
| Unresolved Screen status | 6 | Surface existing review or block status; route to Elena, never clear automatically |
| Undisclosed related-party use of proceeds | 5 | Flag missing disclosure or potential inconsistency for human review |

A file can have more than one reason. These counts describe the returned-file sample, not the incidence across all 118 files or time lost per reason. Nine wrong-entity filings involved nine relationship managers, suggesting a cross-desk pattern worth investigating.

Sources: [Case overview](../marlow/README.md), [Cast](../marlow/cast.md), [Desk sample](../marlow/desk-sample.md).

</details>

## 3. A rough system sketch

### TO-BE | AI-assisted preparation and early compliance validation

Read only permitted records, apply agreed deterministic checks where possible, use AI for evidence extraction and a source-linked memo draft, and flag gaps before formal review. Priya retains ownership of the draft and signs the pack; Elena retains compliance and screening authority.

```mermaid
flowchart LR
    A(["T0: Credit request"]) --> B["Read permitted records<br/>and extract evidence"]
    B --> C["Check four return reasons<br/>and draft memo with sources"]
    C --> D["Priya reviews draft;<br/>Elena reviews compliance"]
    D --> E{"Ready for<br/>committee?"}
    E -->|No| F["Priya resolves gaps;<br/>Elena handles exceptions"]
    F --> B
    E -->|Yes| G["Priya signs<br/>committee pack"]
    G --> H(["T1: Committee pack"])
    H -.-> I["Committee decides"]

    classDef boundary fill:#e8edff,stroke:#4263eb,color:#111827
    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef downstream fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A,H boundary
    class B,C system
    class D,G human
    class E decision
    class F exception
    class I downstream
```

**Measured boundary: same T0 to T1, target median ≤5 days.** Blue process blocks represent proposed system work, orange blocks are human actions, red blocks are rework or exceptions, purple diamonds are decisions, and the gray block is downstream of the measured boundary.

**Control boundary:** the system may read authorized data and produce a draft, evidence references and exception flags. Missing, inaccessible or contradictory evidence must be surfaced, not guessed or treated as a passed check. Priya signs and submits; Elena clears or escalates Screen; the committee decides credit; Ruth records the minute; Sam books the facility only after the minute exists. No autonomous credit approval, screening clearance, committee submission, facility booking or money movement.

<details>
<summary><strong>Supporting detail: intervention hypotheses and safeguards</strong></summary>

| Intervention | Expected mechanism | Proposed validation |
|---|---|---|
| Consolidate authorized evidence | Reduce repeated manual lookup and copying | Observe handling time and record retrieval steps |
| Validate completeness and entity match early | Reduce avoidable returns | Compare flagged gaps with Elena's reviewed outcomes |
| Surface unresolved screening and disclosure issues | Make blockers visible before submission | Check missed issues and false alarms with compliance |
| Generate a source-linked draft | Reduce memo preparation time without inventing evidence | Measure preparation and review time, verify citations |
| Keep human approval and exception handling | Prevent unauthorized decisions | Verify sign-off, permissions and exception paths |

Use plain code for validated checklist rules and exact comparisons, AI only where evidence extraction or drafting benefits from it. The exact policy logic, data access, tool permissions and automation slice are not confirmed at day one; they are discovery and design decisions for subsequent modules.

</details>

## 4. How we will know it works

Dana funds the pilot only if both agreed conditions hold on the same 15 consecutive files: a request-to-committee-pack median of five days or fewer, and zero returns for the four specified reasons on permitted pilot checks. Sam accepts ownership if two analysts can run a file without the prototype builder and the handover fits on four pages.

| Acceptance gate | Evidence | Accountable person |
|---|---|---|
| Median ≤5 days | T0 and T1 for 15 consecutive files | Dana Ruiz |
| Zero specified in-scope returns | Compliance return log, reason and permitted-check scope | Dana Ruiz, with Elena validating reasons |
| Independent operation | Two analysts run a file without the builder; handover ≤4 pages | Sam Okonkwo |

Checkpoint: 20 November 2026. Exit: 18 December 2026.

<details>
<summary><strong>Supporting detail: proposed measurement and evaluation plan</strong></summary>

- Define T0 as the received credit request and T1 as the committee pack milestone, using the same definitions as the historical baseline. Confirm the authoritative timestamps, calendar versus business days, treatment of waiting time and unfinished cases before the pilot.
- Register 15 consecutive in-scope files before testing. Do not select only easy or successful cases. Report unfinished or excluded cases explicitly and agree treatment with Dana rather than declaring an incomplete sample a pass.
- Calculate the median from individual elapsed times. With 15 completed files, the eighth value in ascending order must be at most five days. This does not require every file to finish within five days.
- Track the four in-scope return reasons separately. Monitor all-cause returns, time spent collecting documents, waiting, rework and human review as diagnostics, not additional sponsor-approved funding targets.
- Compare stage-level durations to locate the critical path. Removing six days from the median must be demonstrated by measured outcomes, not estimated by adding stage medians or assuming that every return consumes the same time.
- Proposed technical safeguards: evaluate missed compliance flags, incorrect source references and unauthorized actions before increasing autonomy. Agree cases and thresholds with Elena in Module 2. These are proposed technical gates, not existing contractual KPIs.

</details>

## 5. What we don't know yet

1. What are the actual start, end, branching criteria and document checklists for facility opens, increases and relevant client categories?
2. Which delays are caused by missing evidence, waiting, repeat work or other dependencies, and can eliminating the four in-scope return reasons realistically deliver the required six-day median reduction?
3. What are the root causes of the recurring issues, and what previous remediation attempts succeeded or failed?
4. Which policies, data and tools may the pilot use, and which actions or exceptions require human approval?
5. Which records establish T0, T1 and return reasons, and how are incomplete cases and permitted-check scope handled?

## 6. The ask

Dana: Confirm the pilot slice, KPI interpretation, checkpoint and stakeholder availability. Sam: Provide representative historical files, process variants, existing checklists, prior remediation records and two analysts. Priya: Allow end-to-end observation of a real file and its workarounds. Elena: Provide applicable policies, permitted checks, approval boundaries and help define expert-verified evaluation cases. Bring recurring patterns, such as wrong-entity filing, to the platform team for review and potential product reuse.

**Day-one decision:** proceed with discovery of a narrowly scoped, human-controlled pilot. Do not promise the five-day outcome or production deployment until the actual workflow, permissions and causal assumptions have been validated.
