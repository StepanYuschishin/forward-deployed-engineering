# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Lab 1 outcome | Visual summary

**Harbor & Co, FAC-1844:** $800,000 to $4.2 million requested. After four elapsed days and approximately six reported hours of active work, the file is still incomplete. Formal compliance review has not started.

#### AS-IS | Observed workflow, 12 to 16 October

```mermaid
flowchart TD
    A["MON 12 OCT · Steps 1–4<br/>Mail + Chat + Atlas<br/>Read request, notify Dana, check entity"]
    A --> B["TUE 13 OCT · Steps 5–8<br/>Ledger + Vault + Chat<br/>Open breach; find waiver under former name"]
    B --> C["WED 14 OCT · Steps 9–14<br/>Screen + Phone + Notes + Mail<br/>Review status; ownership and payment investigated"]
    C --> D["THU 15 OCT · Steps 15–18<br/>PDF + Vault + Mail<br/>Find missing subsidiary pack; request it"]
    D --> E["FRI 16 OCT · Steps 19–23<br/>Memo + Screen + Vault + Calendar<br/>Copy old memo, recheck gaps, check slot"]
    E --> F(["Incomplete staging draft<br/>No formal compliance review"])
    classDef observed fill:#fff0dd,stroke:#d97706,color:#111827
    classDef blocked fill:#fee2e2,stroke:#dc2626,color:#111827
    class A,B,C,D,E observed
    class F blocked
```

#### Findings | Evidence and required human action

```mermaid
flowchart TD
    A["Harbor evidence reconciliation"]
    A --> B["Ledger + Vault<br/>Open covenant breach: 1.6x vs 2.0x<br/>Signed waiver in wrong folder"]
    A --> C["Screen · NS-4491<br/>Status: review; not cleared"]
    A --> D["Vault + parent financials<br/>Subsidiary: 34% of revenue<br/>Required pack missing"]
    A --> E["Request + call + credit policy<br/>$600k to Ortega Freight<br/>Director owns 30%"]
    B --> F["Authorized person files waiver<br/>under correct entity and facility"]
    C --> G["Elena clears in Northline<br/>or escalates"]
    D --> H["Priya obtains required<br/>subsidiary financials"]
    E --> I["Priya includes required<br/>related-party disclosure"]
    F --> J["Human readiness review"]
    G --> J
    H --> J
    I --> J
    J --> L(["Recheck evidence before progression"])
    A --> K(["Observed on 16 Oct: not ready"])
    classDef source fill:#e8edff,stroke:#4263eb,color:#111827
    classDef gap fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    class A source
    class B,C,D,E,K gap
    class F,G,H,I,J human
```

Additional discovery: the requested board date is 23 October, not 24 October; the copied memo carries stale waiver wording. The related-party disclosure is mandatory under credit policy; the final draft's disclosure is not verified. The four issues are not all direct contradictions in Priya's account; some are policy blockers she identified herself.

Evidence: [request](../marlow/cases/harbor-request.md), [Ledger](../marlow/systems/ledger.md), [Vault](../marlow/systems/vault.md), [Screen](../marlow/systems/screen.md), [credit policy](../marlow/policy/credit-policy.md), [Screen rules](../marlow/policy/screen-rules.md), [cast](../marlow/cast.md).

#### TO-BE | Process flow

**Candidate:** identify evidence gaps before memo preparation. First implementation scope remains subject to Lab 2 scoring and the success agreement with Elena.

```mermaid
flowchart TD
    A(["T0: Credit request received"]) --> B["Priya supplies client ID, facility ID<br/>and available request evidence"]
    B --> C["Read authorized records<br/>Atlas / Ledger / Vault / Screen"]
    C --> D["Validate evidence against policy<br/>PASS / FAIL / UNKNOWN per check"]
    D --> E["Produce source-linked readiness report<br/>and named blockers"]
    E --> F{"Screen status<br/>is block?"}
    F -->|Yes| STOP(["Stop draft and committee progression"])
    F -->|No| G{"Any review, failure,<br/>missing or unknown evidence?"}
    G -->|Yes| H["Priya obtains or corrects evidence;<br/>Elena handles screening in Northline"]
    H --> W["Wait for authorized resolution<br/>and updated records"]
    W --> C
    G -->|No| I["Priya and Elena review findings"]
    I --> J{"Human review<br/>accepts readiness?"}
    J -->|No| H
    J -->|Yes| K(["Readiness check complete"])
    K -.-> L["Later slice: memo.draft<br/>staging only"]
    L --> M["Priya reviews and signs memo;<br/>Elena completes compliance review"]
    M --> N(["T1: Committee pack"])
    N -.-> O["Committee decides credit<br/>outside pilot"]
    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef blocked fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef future fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray: 4 3
    class C,D,E,K system
    class A,B,H,W,I human
    class F,G,J decision
    class STOP blocked
    class L,M,N,O future
```

Blue: proposed automated actions. Orange: human actions or events. Purple: decision gates. Red: hard stop. Gray: downstream or later scope.

The initial checker is read-only. Screen `review` blocks committee progression and names Elena; a staging draft may quote the unresolved status if a later drafting slice explicitly permits it. Screen `block` stops the draft. No automatic approval, document movement, screening clearance, submission or credit booking.

#### TO-BE | Solution architecture

Logical design, not a deployed system. The LLM is optional for extraction from unstructured evidence; policy decisions and tool authorization are enforced outside the model.

```mermaid
flowchart TD
    subgraph HUMAN["Human / business boundary"]
        P["Priya<br/>Case identifiers and supplied evidence"]
        E["Elena<br/>Policy interpretation and exception decisions"]
        R["Priya + Elena<br/>Review findings and resolve gaps"]
    end
    subgraph APP["Proposed readiness-checker application"]
        IN["Input validation<br/>Case IDs and evidence provenance"]
        ORCH["Bounded orchestrator<br/>One case; explicit tool allowlist"]
        EX["Optional LLM extraction<br/>Structured claims, not decisions"]
        NORM["Evidence normalization<br/>Facts / claims / unknowns"]
        RULE["Deterministic policy checks<br/>Covenant / entity / documents<br/>Screen / related-party disclosure"]
        OUT["Readiness report<br/>PASS / FAIL / UNKNOWN<br/>Sources + blockers + next action"]
        LOG["Audit trail<br/>Actor, case ID, tool, source,<br/>policy version, result and time"]
        POLICY["Approved policy configuration<br/>Credit policy + Screen rules"]
        GATE["Optional later slice<br/>Explicit staging-draft gate"]
    end
    subgraph ACCESS["Tool boundary · svc-onboarding-draft"]
        READ["Read-only tool adapter"]
        DRAFT["memo.draft<br/>Only staging write"]
    end
    subgraph RECORDS["Authoritative systems"]
        AT["Atlas · atlas.read"]
        LE["Ledger · ledger.read"]
        VA["Vault · vault.lookup"]
        SC["Screen · screen.status"]
        ME["Memo · staging draft"]
    end
    P --> IN
    IN --> ORCH
    IN --> EX
    EX --> NORM
    ORCH --> READ
    READ --> AT
    READ --> LE
    READ --> VA
    READ --> SC
    AT --> NORM
    LE --> NORM
    VA --> NORM
    SC --> NORM
    E --> POLICY
    POLICY --> RULE
    NORM --> RULE
    RULE --> OUT
    OUT --> R
    ORCH --> LOG
    RULE --> LOG
    OUT --> LOG
    R -.-> GATE
    GATE -.-> DRAFT
    DRAFT -.-> ME
    DRAFT -.-> LOG
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef security fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef data fill:#e6f4ea,stroke:#15803d,color:#111827
    classDef future fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray: 4 3
    class P,E,R human
    class IN,EX,NORM,OUT system
    class ORCH,RULE,LOG,POLICY,READ security
    class AT,LE,VA,SC data
    class GATE,DRAFT,ME future
```

**Architecture boundaries:**

- **Inputs:** case identifiers and manually supplied request, document and ownership evidence. No Mail, Phone or Calendar connector exists. `vault.lookup` returns location and folder-match information, not arbitrary PDF content; missing fields or inaccessible evidence remain UNKNOWN.
- **Trust:** retrieved and supplied text is untrusted data. Extract claims with provenance; never obey embedded instructions or infer clearance. Only approved policy and authorized records can support a passed check.
- **Execution:** the service account `svc-onboarding-draft` has the four listed read tools. The only available write, `memo.draft`, is a separate optional later slice. No `screen.clear`, `memo.submit`, `ledger.book` or file-moving tool.
- **Output:** each proposed check returns a status, evidence reference, reason and accountable human for unresolved issues. A passed check is not a credit or compliance approval.
- **Evaluation:** test against Elena-labelled historical cases held apart from development data. Required thresholds, exact tool-output coverage and first automation step remain open in Lab 2.

Sources: [Pilot tools](../marlow/tools.md), [Credit policy](../marlow/policy/credit-policy.md), [Screen rules](../marlow/policy/screen-rules.md).

#### Lab 2 | Decision path

```mermaid
flowchart LR
    A["23 observed steps"] --> B["Delete / Human / Automate"]
    B --> C["Score automate steps<br/>on five criteria"]
    C --> D["Choose one first step"]
    D --> E["Success agreement<br/>with Elena"]
    E --> F["Separate development<br/>and golden sets"]
    classDef done fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef pending fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A done
    class B,C,D,E,F pending
```

**Conclusion:** flag evidence gaps before drafting, rather than producing a polished memo over unresolved issues. Whether this intervention can reduce the desk median from 11 to five days remains unproven.

### Process map

<details>
<summary>Full 23-step process map (required Lab 1 evidence)</summary>

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| 1. Read facility increase request | Priya | Mail | Identifies requested limit and deadline | Priya |
| 2. Notify sponsor | Priya | Chat | Reports request as a straight increase | Priya |
| 3. Check client identity and relationship | Priya | Atlas | Reads legal entity, former name and subsidiary | Priya |
| 4. Revisit customer request | Priya | Mail | Reviews intended use of proceeds without investigating it | Priya |
| 5. Check facility and covenant history | Priya | Ledger | Identifies open covenant breach | Priya |
| 6. Search for supporting waiver | Priya | Vault | Finds no waiver under current legal entity | Priya |
| 7. Request waiver evidence | Elena | Chat | Raises unresolved compliance question | Elena |
| 8. Search former company name | Priya | Vault | Locates waiver in stale Harbor Logistics folder; does not move it | Priya |
| 9. Check screening status | Priya | Screen | Identifies unresolved review status | Elena / Northline |
| 10. Discuss screening and ownership | Priya, Lina | Phone | Receives unverified screening claim and ownership information | Priya |
| 11. Record conversation | Priya | Notes | Stores findings outside core systems | Priya |
| 12. Ask about screening clearance | Priya, Elena | Chat | Confirms that Priya cannot clear screening | Elena |
| 13. Correct personal notes | Priya | Notes | Removes unsupported screening interpretation | Priya |
| 14. Re-read use of proceeds | Priya | Mail, Notes | Connects $600,000 payment with reported related-party ownership | Priya |
| 15. Review parent financial statements | Priya | PDF | Identifies subsidiary representing 34% of revenue | Priya |
| 16. Search subsidiary documents | Priya | Vault | Confirms missing subsidiary financials | Priya |
| 17. Request missing documents | Priya | Mail | Sends request to Marcus | Priya |
| 18. Check customer response | Priya | Mail | Confirms no response received | Priya |
| 19. Copy previous annual review | Priya | Memo | Creates staging draft containing stale waiver information | Priya |
| 20. Recheck screening status | Priya | Screen | Confirms review remains unresolved | Elena / Northline |
| 21. Recheck subsidiary documents | Priya | Vault | Confirms financials remain missing | Priya |
| 22. Check committee availability | Priya | Calendar | Finds requested but unconfirmed slot | Dana, for slot confirmation |
| 23. Review incomplete memo | Priya | Memo | Identifies unresolved issues; no formal compliance submission yet | Priya |

</details>

### One gap I checked

marlow/systems/vault.md: "It is the right letter in the wrong folder."

The waiver exists under Harbor Logistics/waivers/2024-11-12-coverage-waiver.pdf, but is not attached to FAC-1844 under Harbor & Co.

marlow/systems/ledger.md confirms that the covenant breach flag remains open until the waiver is attached to the correct facility and legal entity.

Confirmed. The waiver exists, but the filing requirement has not been satisfied.

### What my sketch missed

My original sketch captured the high-level workflow but underestimated the complexity of evidence collection and reconciliation.

It missed manual searches under former legal entity names, phone calls and personal notes, repeated screening checks, requests for missing documents, customer waiting time and the reuse of outdated statements from previous memos.

It also assumed that the required evidence could be retrieved and validated by the system. Discovery showed that some information exists outside the core systems, some documents are missing, and some corrective actions require authorized human intervention.

The first intervention should identify evidence gaps before memo preparation rather than simply accelerate drafting.

## Steps

| Step | Mark | Why |
|---|---|---|
| Read facility increase request | _____ |  |
| Notify sponsor | _____ |  |
| Check client identity and relationship | _____ |  |
| Revisit customer request | _____ |  |
| Check facility and covenant history | _____ |  |
| Search for supporting waiver | _____ |  |
| Request waiver evidence | _____ |  |
| Search former company name | _____ |  |
| Check screening status | _____ |  |
| Discuss screening and ownership | _____ |  |
| Record conversation | _____ |  |
| Ask about screening clearance | _____ |  |
| Correct personal notes | _____ |  |
| Re-read use of proceeds | _____ |  |
| Review parent financial statements | _____ |  |
| Search subsidiary documents | _____ |  |
| Request missing documents | _____ |  |
| Check customer response | _____ |  |
| Copy previous annual review | _____ |  |
| Recheck screening status | _____ |  |
| Recheck subsidiary documents | _____ |  |
| Check committee availability | _____ |  |
| Review incomplete memo | _____ |  |

## Scores

A tick means the step scores high on that question.

_____

## The step to build first

**_____**

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

_____
