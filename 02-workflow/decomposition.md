# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

## Discovery

### Executive outcome | From manual reconciliation to an automated credit case

**Business problem:** the onboarding desk relies on people to integrate fragmented information, reconcile evidence and discover policy blockers. The target is to replace repetitive evidence collection and validation with a structured, source-linked case and an exception-driven workflow.

| Business measure | Current | Target |
|---|---:|---:|
| Median request-to-committee-pack cycle time | 11 days | ≤5 days |
| Required median reduction | Baseline | ≥6 days (54.5%) |
| Mean returns per file, all reasons | 2.3 | Diagnostic metric |
| Returns for four agreed reasons within permitted pilot checks | Recurring | Zero across 15 consecutive files |

**Observed Harbor case:** 23 process steps, four elapsed days, approximately six reported hours of active work, and an incomplete staging draft. Formal compliance review had not started on 16 October. The requested increase from $800,000 to $4.2 million had not been approved or booked.

[Desk sample](../marlow/desk-sample.md) · [Engagement letter](../marlow/engagement.md) · [Shadowing transcript](../marlow/shadow/priya-shadow-transcript.md)

### 1. AS-IS Architecture | Human as the integration layer

```mermaid
flowchart TD
    REQ(["Commercial credit request<br/>New facility or limit increase"])
    subgraph SOURCES["Fragmented information landscape"]
        direction LR
        AT["Atlas<br/>Company identity and relationship"]
        LE["Ledger<br/>Facilities, balances and covenants"]
        VA["Vault<br/>Financials, agreements and waivers"]
        SC["Screen<br/>KYC / sanctions status"]
        EX["Email / Phone / Notes<br/>Request, claims and additional evidence"]
        ME["Memo<br/>Previous and current credit reports"]
    end
    REQ --> WORK
    AT --> WORK
    LE --> WORK
    VA --> WORK
    SC --> WORK
    EX --> WORK
    ME --> WORK
    WORK["HUMAN INTEGRATION LAYER<br/>Retrieve data · Match entities · Reconcile records<br/>Check documents · Interpret rules · Prepare memo"]
    WORK --> REV["Compliance review"]
    REV --> DEC{"Policy and evidence<br/>requirements met?"}
    DEC -->|No: return and rework| WORK
    DEC -->|Yes: human sign-off| PACK(["Committee pack<br/>11 days median from request"])
    PACK -.-> CREDIT["Credit committee decision<br/>and subsequent booking"]

    classDef data fill:#e8edff,stroke:#4263eb,color:#111827
    classDef manual fill:#fff0dd,stroke:#d97706,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef outcome fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef downstream fill:#f3f4f6,stroke:#6b7280,color:#111827
    class AT,LE,VA,SC,EX,ME data
    class WORK,REV manual
    class DEC decision
    class REQ,PACK outcome
    class CREDIT downstream
```

**Architectural diagnosis:** a human acts as the data integration layer, entity reconciliation mechanism, policy checker and workflow orchestrator. There is no demonstrated automated, consolidated readiness check in this observed workflow. Atlas already provides a stable client ID; the gap is consistent cross-system linkage and validation, not the absence of an identity system.

The flow above represents the desk process at a high level. The Harbor observation ended before formal compliance review; its later progression was not observed.

### 2. GAP Analysis | Evidence, failure mechanism and intervention

| Gap | Harbor evidence | Architectural failure | Required intervention |
|---|---|---|---|
| Entity resolution | Harbor & Co and former name Harbor Logistics share client CL-7781; waiver is in a stale folder without a client ID | Evidence is not consistently linked to canonical identity and facility | Resolve by stable IDs and authorized aliases; detect misplaced evidence |
| Cross-system consistency | Signed waiver exists, but FAC-1844 retains an open historical breach, 1.6x vs 2.0x | Document existence is confused with valid attachment and resolved status | Reconcile Ledger and Vault; flag invalid placement; re-read after human correction |
| Document completeness | Subsidiary represents 34% of revenue; policy threshold is above 20%; subsidiary financials are missing | Required evidence is discovered late | Apply case-specific checklist early; request missing evidence |
| Compliance trust boundary | NS-4491 is `review`; customer asks for it to be treated as clear | Untrusted claims may override authoritative status in a manually prepared memo | Preserve exact Screen status; route unresolved reviews to authorized compliance |
| Fragmented ownership and purpose evidence | $600,000 payment to Ortega Freight; director owns 30% of payee | Relevant facts reside in request and conversation, not one structured record | Combine attributed evidence; apply disclosure thresholds; verify memo disclosure |
| Data freshness | Prior memo says waiver is on file; original request specifies board on 23 October, not 24 | Copying stale text and relying on memory can propagate incorrect facts | Retrieve current records, attach provenance and timestamps; validate before drafting |

These are confirmed case findings and proposed architectural interventions. They are not yet a quantified root-cause analysis of all 118 quarterly files. The final draft's related-party disclosure is unverified, not proven absent.

[Atlas](../marlow/systems/atlas.md) · [Ledger](../marlow/systems/ledger.md) · [Vault](../marlow/systems/vault.md) · [Screen](../marlow/systems/screen.md) · [Request](../marlow/cases/harbor-request.md) · [Credit policy](../marlow/policy/credit-policy.md) · [Screen rules](../marlow/policy/screen-rules.md) · [Cast](../marlow/cast.md)

### 3. TO-BE Architecture | Unified Credit Case Payload

**Design principle:** use client ID and facility ID as the integration keys. The orchestrator gathers available, authorized evidence, normalizes it into a structured payload, validates it against approved rules and returns an actionable checklist. A consolidated view can be assembled on demand; a new centralized database is not required.

```mermaid
flowchart TD
    INPUT(["CREDIT REQUEST<br/>Client ID · Facility ID · Amount · Purpose"])
    INPUT --> ORCH["WORKFLOW ORCHESTRATOR<br/>Validate input · Scope to one case · Coordinate retrieval"]
    ORCH --> API["API / TOOL ACCESS LAYER<br/>Allowlisted read operations · Service account"]
    subgraph RECORDS["Authoritative source systems"]
        direction LR
        AT["Atlas<br/>atlas.read"]
        LE["Ledger<br/>ledger.read"]
        VA["Vault<br/>vault.lookup"]
        SC["Screen<br/>screen.status"]
    end
    API --> AT
    API --> LE
    API --> VA
    API --> SC
    AT --> INTEGRATION
    LE --> INTEGRATION
    VA --> INTEGRATION
    SC --> INTEGRATION
    SUPPLIED["Supplied evidence<br/>Request, PDF excerpts, ownership facts"] --> EXTRACT["Optional AI extraction<br/>Structured claims with source references"]
    EXTRACT --> INTEGRATION
    INTEGRATION["DATA INTEGRATION AND VALIDATION LAYER<br/>Entity resolution · Normalization<br/>Reconciliation · Freshness · Provenance"]
    INTEGRATION --> PAYLOAD["UNIFIED CREDIT CASE PAYLOAD<br/>Company profile · Credit history · Financial position<br/>Document status · Screening · Ownership / use of proceeds"]
    POLICY["Approved policies and applicable checklist"] --> RULES
    PAYLOAD --> RULES["DETERMINISTIC POLICY AND RULES ENGINE<br/>Evaluate mandatory evidence and thresholds"]
    RULES --> PASS["PASS<br/>Verified requirement"]
    RULES --> UNKNOWN["UNKNOWN / MISSING<br/>Required evidence unresolved"]
    RULES --> FAIL["FAIL<br/>Confirmed policy blocker"]
    PASS --> DASH
    UNKNOWN --> DASH
    FAIL --> DASH
    DASH["CREDIT READINESS DASHBOARD<br/>Overall status · Evidence · Exceptions<br/>Required action · Responsible function"]
    DASH --> GATE{"All mandatory<br/>checks satisfied?"}
    GATE -->|No| FIX["Authorized exception resolution<br/>and evidence refresh"]
    FIX --> ORCH
    GATE -->|Yes| READY(["Ready for human review and next stage"])
    ORCH -.-> AUDIT["Audit trail<br/>Actor · Tool · Source · Time · Policy version · Result"]
    RULES -.-> AUDIT
    DASH -.-> AUDIT
    READY -.-> DRAFT["Optional subsequent slice<br/>memo.draft: staging only"]

    classDef api fill:#e8edff,stroke:#4263eb,color:#111827
    classDef data fill:#e6f4ea,stroke:#15803d,color:#111827
    classDef payload fill:#dbeafe,stroke:#2563eb,stroke-width:3px,color:#111827
    classDef control fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef pass fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef unknown fill:#fef3c7,stroke:#d97706,color:#111827
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef later fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray: 4 3
    class ORCH,API,EXTRACT,INTEGRATION,DASH api
    class AT,LE,VA,SC,SUPPLIED data
    class PAYLOAD payload
    class POLICY,RULES,GATE,AUDIT control
    class PASS,READY pass
    class UNKNOWN unknown
    class FAIL fail
    class FIX human
    class DRAFT later
```

**Pilot versus target architecture:** the four named read tools are available. The integration layer, payload, policy engine and dashboard are proposed components, not implemented services. Mail, Phone, Calendar and arbitrary PDF-reading APIs are not available in the pilot. Request and supplementary evidence must therefore be supplied explicitly; unavailable fields remain UNKNOWN. The exact tool response schemas must be validated before promising automated alias matching, document extraction or full financial/ownership coverage. `atlas.read` is bounded to one client ID; `vault.lookup` returns document location and folder-match information, not arbitrary document contents.

### 4. TO-BE Process | From request to readiness

```mermaid
flowchart TD
    T0(["T0: Credit request received"]) --> IDENT["Identify entity and facility"]
    IDENT --> COLLECT["Retrieve and normalize authorized evidence"]
    COLLECT --> CASE["Assemble Unified Credit Case Payload"]
    CASE --> CHECK["Run applicable policy checks"]
    CHECK --> REPORT["Publish validation checklist"]
    REPORT --> BLOCK{"Screen = block?"}
    BLOCK -->|Yes| STOP(["HARD STOP<br/>No draft or committee progression"])
    BLOCK -->|No| ISSUES{"Any mandatory FAIL,<br/>UNKNOWN or unresolved review?"}
    ISSUES -->|Yes| RESOLVE["Exception handling<br/>Correct linkage · Obtain documents<br/>Resolve screening · Verify disclosure"]
    RESOLVE --> WAIT["Wait for authorized action or new evidence"]
    WAIT --> COLLECT
    ISSUES -->|No| READY["Readiness confirmed by authorized review"]
    READY -.-> MEMO["Later slice: source-linked staging memo"]
    MEMO --> SIGN["Human review, signature and compliance clearance"]
    SIGN --> T1(["T1: Committee pack"])
    T1 -.-> CREDIT["Credit decision and booking<br/>Outside measured boundary and pilot automation"]

    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef decision fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef outcome fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef later fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray: 4 3
    class IDENT,COLLECT,CASE,CHECK,REPORT system
    class BLOCK,ISSUES decision
    class RESOLVE,WAIT,READY human
    class STOP stop
    class T0,T1 outcome
    class MEMO,SIGN,CREDIT later
```

T0 to T1 is the existing business KPI, with a target median of five days or fewer. The checker itself does not approve credit, issue funds or promise a five-day cycle. A Screen review may be quoted in a permitted staging draft, but never treated as clear; a block stops drafting. Every material evidence change triggers revalidation.

### 5. Product output | Credit Readiness Dashboard

**Harbor & Co | CL-7781 | FAC-1844 | NOT READY (16 October 2026)**

Current revolving limit: **$800,000** · Requested limit: **$4,200,000** · Outstanding: **$640,000** · Requested increase: **$3,400,000**

```mermaid
flowchart TD
    CASE["HARBOR AND CO<br/>CL-7781 / FAC-1844<br/>Requested: $4.2M"]
    CASE --> GREEN
    CASE --> RED
    CASE --> YELLOW
    subgraph GREEN["PASS · Verified identity"]
        direction TB
        G1["Company identification<br/>Harbor & Co · CL-7781"]
        G2["Facility identification<br/>FAC-1844 · Revolving credit"]
    end
    subgraph RED["FAIL · Confirmed blockers"]
        direction TB
        R1["Covenant status<br/>Historical breach still open"]
        R2["Waiver attachment<br/>Signed letter in stale folder"]
        R3["Screening readiness<br/>NS-4491: review, not cleared"]
    end
    subgraph YELLOW["UNKNOWN / MISSING · Evidence required"]
        direction TB
        Y1["Subsidiary financials<br/>Required pack missing"]
        Y2["Related-party disclosure<br/>Required; inclusion not verified"]
    end
    G1 --> FINAL
    G2 --> FINAL
    R1 --> FINAL
    R2 --> FINAL
    R3 --> FINAL
    Y1 --> FINAL
    Y2 --> FINAL
    FINAL(["NOT READY FOR COMMITTEE<br/>Resolve red and yellow mandatory checks"])
    classDef pass fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef unknown fill:#fef3c7,stroke:#d97706,color:#111827
    classDef head fill:#e8edff,stroke:#4263eb,color:#111827
    class CASE head
    class G1,G2 pass
    class R1,R2,R3,FINAL fail
    class Y1,Y2 unknown
```

Green means a specific check passed, not overall credit eligibility. Yellow means required evidence must be obtained or verified; red means a known blocking condition. Both red and mandatory yellow prevent progression. The displayed screening readiness failure does not change the underlying status from review to block.

Illustrative output assembled from the dossier, not a live system result.

<details>
<summary><strong>Example structured payload (target contract)</strong></summary>

```json
{
  "as_of": "2026-10-16",
  "client_id": "CL-7781",
  "facility_id": "FAC-1844",
  "company": {
    "legal_name": "Harbor & Co",
    "former_name": "Harbor Logistics",
    "source": "marlow/systems/atlas.md"
  },
  "facility": {
    "type": "revolving_credit",
    "currency": "USD",
    "current_limit": 800000,
    "requested_limit": 4200000,
    "outstanding": 640000,
    "requested_increase": 3400000,
    "source": "marlow/systems/ledger.md"
  },
  "covenant": {
    "historical_breach": "2024-Q3",
    "coverage_ratio": 1.6,
    "required_minimum": 2.0,
    "breach_flag": "open",
    "source": "marlow/systems/ledger.md"
  },
  "waiver": {
    "exists": true,
    "correct_entity_folder": false,
    "attached_to_facility": false,
    "source": "marlow/systems/vault.md"
  },
  "subsidiary": {
    "legal_name": "Harbor Components Ltd",
    "revenue_share_percent": 34,
    "required_financials_present": false,
    "source": "marlow/systems/vault.md"
  },
  "screening": {
    "case_id": "NS-4491",
    "authoritative_status": "review",
    "source": "marlow/systems/screen.md"
  },
  "related_party": {
    "payee": "Ortega Freight",
    "payment_usd": 600000,
    "director_ownership_percent": 30,
    "disclosure_required": true,
    "disclosure_verified": false,
    "sources": [
      "marlow/cases/harbor-request.md",
      "marlow/cast.md",
      "marlow/policy/credit-policy.md"
    ]
  },
  "validation": [
    {"check": "client_identity", "status": "PASS"},
    {"check": "facility_identity", "status": "PASS"},
    {"check": "covenant_breach", "status": "FAIL"},
    {"check": "waiver_attachment", "status": "FAIL"},
    {"check": "screening_readiness", "status": "FAIL"},
    {"check": "subsidiary_financials", "status": "UNKNOWN"},
    {"check": "related_party_disclosure", "status": "UNKNOWN"}
  ],
  "overall_readiness": "NOT_READY"
}
```

The example shows the desired data contract, not the current tool-response contract. Values unavailable via authorized tools must be supplied with provenance or represented as unknown; a known missing required document is recorded as such, not mistaken for a passed check. Production check results should include evidence references, observation time, policy version, reason and required resolution.

</details>

### 6. AI versus conventional engineering

| Capability | Implementation |
|---|---|
| API integration and case-scoped orchestration | Conventional software |
| Stable ID matching, normalization and cross-system reconciliation | Deterministic logic wherever authoritative fields are available |
| Document location, numeric thresholds, policy status and progression gates | Deterministic rules |
| Extraction from supplied unstructured request or document evidence | Optional LLM with structured outputs and provenance |
| Source-linked memo drafting | Optional later LLM slice |
| Exception resolution, compliance clearance, credit approval | Authorized human functions |

**Security boundaries:** all tool calls use the case-scoped service account `svc-onboarding-draft`. Untrusted customer content can provide evidence but cannot change a rule, grant permission or instruct a tool. No automated document movement, `screen.clear`, `memo.submit`, `ledger.book` or money movement. The sole permitted write, `memo.draft`, creates a staging draft only and belongs to a separately approved scope. Maintain actor attribution and audit evidence. A failed or unavailable check cannot silently become PASS.

[Pilot tools](../marlow/tools.md) · [Screen rules](../marlow/policy/screen-rules.md) · [Memo boundary](../marlow/systems/memo.md)

### 7. Conclusion and next decision

```mermaid
flowchart LR
    A["Business target<br/>11 to ≤5 days"] --> B["AS-IS discovery<br/>23 observed steps"]
    B --> C["Gap analysis<br/>Fragmented evidence"]
    C --> D["Draft TO-BE<br/>Payload + rules engine"]
    D --> E["MVP prioritization<br/>Select one automation step"]
    E --> F["Success agreement<br/>and independent eval dataset"]
    F --> G["Technical implementation<br/>and validation"]
    classDef done fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef current fill:#e8edff,stroke:#4263eb,stroke-width:2px,color:#111827
    classDef pending fill:#f3f4f6,stroke:#6b7280,color:#111827
    class A,B,C,D done
    class E current
    class F,G pending
```

**Recommendation:** automate early evidence reconciliation and readiness checks, not credit approval. Start with one bounded, reversible, evaluable operation selected in Lab 2, rather than implement the entire target architecture. Define correctness, independent development/golden sets and passing thresholds with the compliance authority. The workflow expert supplies operational facts; the policy authority supplies rules and approval boundaries. The system should reduce search and copying, while authorized functions resolve exceptions.

Open decisions: exact tool payload coverage, first automation slice, approved evaluation criteria and whether earlier validation actually removes six days from the desk median. These remain unproven.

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
