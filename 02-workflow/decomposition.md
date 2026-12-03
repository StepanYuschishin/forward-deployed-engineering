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

**Proposed target-process classification:** 13 Automate, 7 Human, 3 Delete. Automate identifies a candidate, not an available integration. Delete removes redundant work after replacement, not source evidence or audit history.

| Step | Mark | Why |
|---|---|---|
| Read facility increase request | Automate | AI: extract structured facts from supplied request text; no Mail connector. |
| Notify sponsor | Human | Business communication and judgment; no Chat tool. |
| Check client identity and relationship | Automate | Code: retrieve canonical identity and owner using atlas.read. |
| Revisit customer request | Delete | Capture the required facts at initial intake; retain any new evidence. |
| Check facility and covenant history | Automate | Code: retrieve Ledger balances, covenants and breach flags. |
| Search for supporting waiver | Automate | Code: locate waiver and validate filing using available Atlas, Ledger and Vault metadata. |
| Request waiver evidence | Human | Authorized communication and follow-up; system can flag the need. |
| Search former company name | Automate | Code: resolve aliases where authorized records support it; otherwise refer to human search. |
| Check screening status | Automate | Code: retrieve exact Screen status; never clear it. |
| Discuss screening and ownership | Human | Customer communication and confirmation of evidence. |
| Record conversation | Human | Record and attest facts from outside available tools; preserve provenance. |
| Ask about screening clearance | Human | Authorized compliance decision required. |
| Correct personal notes | Delete | Remove redundant correction work after validated evidence replaces it; preserve corrections and audit history. |
| Re-read use of proceeds | Automate | AI: extract and reconcile supplied payment and ownership evidence; no Mail or Notes connector. |
| Review parent financial statements | Automate | AI: extract relevant facts from supplied financial evidence, not financial approval; no PDF content reader. |
| Search subsidiary documents | Automate | Code: look up required document type when the tool supports it. |
| Request missing documents | Human | External communication; no authorized sending tool. |
| Check customer response | Automate | Code: monitor responses after an approved Mail integration exists. |
| Copy previous annual review | Delete | Eliminate blind copying, not legitimate historical records; use current evidence. |
| Recheck screening status | Automate | Code: refresh authoritative status using screen.status. |
| Recheck subsidiary documents | Automate | Code: reuse document lookup after evidence changes. |
| Check committee availability | Automate | Code: read availability after an approved Calendar integration exists; confirmation remains human. |
| Review incomplete memo | Human | Final review, accountability and sign-off remain human. |

## Scores

### Evidence brief before scoring

Sources: [Desk sample](../marlow/desk-sample.md), [Pilot tools](../marlow/tools.md), [Cast](../marlow/cast.md).

Shared facts: 118 files per quarter (about 40/month); median request-to-pack time 11 days; mean returns 2.3/file. The 30-returned-file sample has overlapping reasons, not mutually exclusive events. No step-level time, cost or execution-frequency measurements are given. The named operational user is the relationship manager, Priya Shah; Elena Voss reviews compliance and resolves or escalates screening. Read-only results are reviewable, but actual error-detection and recovery performance is not measured.

<details>
<summary>Evidence for all 13 Automate candidates (not scores)</summary>

**1. Request intake**
- Frequency: One request per file is a reasonable workflow inference from 118 files/quarter; exact step counts not in the files.
- Cost / returns: Time per step not in the files.
- Failure: Request-specific error count not in the files; missing documents are a desk-level return category.
- Data access: No Mail tool; supplied text is required.

**3. Client identity and relationship**
- Frequency: Not in the files for this individual step.
- Cost / returns: Nine wrong-entity Vault filings in 30 returned files, involving nine different relationship managers; time not in the files.
- Failure: Entity/document mismatch.
- Data access: atlas.read provides legal entity, owner and last meeting note for one client ID.

**5. Facility and covenant history**
- Frequency: Not in the files.
- Cost / returns: Time and returns specifically attributable to covenant lookup not in the files.
- Failure: Breach flags are relevant; specific lookup error count not in the files.
- Data access: ledger.read returns balances, covenants and breach flags for one facility ID.

**6. Supporting waiver lookup**
- Frequency: Not in the files; nine wrong-entity filings are return events, not lookup frequency.
- Cost / returns: Nine wrong-entity and 14 missing-document reasons in 30 returned files; waiver-specific count/time not in the files.
- Failure: Missing or wrongly filed supporting evidence.
- Data access: vault.lookup returns document path and legal-entity folder match; atlas.read and ledger.read provide context, not arbitrary document contents.

**8. Former-name search**
- Frequency: Not in the files.
- Cost / returns: Nine wrong-entity filings in 30 returned files; former-name subset/time not in the files.
- Failure: Stale or incorrect entity folder association is possible; separate count not in the files.
- Data access: No explicit alias-search operation; atlas.read does not promise aliases. Use returned paths if sufficient; otherwise unknown.

**9. Screening status**
- Frequency: Not in the files.
- Cost / returns: Six of 30 returned files had review or block status when the memo was sent; per-step time not in the files.
- Failure: Unresolved status treated as ready.
- Data access: screen.status returns exact status and match string for one client ID; no clearance.

**14. Use-of-proceeds extraction**
- Frequency: Not in the files.
- Cost / returns: Five of 30 returned files had undisclosed related-party use of proceeds; per-step time not in the files.
- Failure: Missing disclosure or relevant evidence.
- Data access: No Mail or Notes tool; require supplied evidence and human confirmation where necessary.

**15. Parent financial statement review**
- Frequency: Not in the files.
- Cost / returns: 14 of 30 returned files had missing source documents; subsidiary-specific count and review time not in the files.
- Failure: Missing supporting financial evidence; extraction error count not in the files.
- Data access: vault.lookup returns location, not arbitrary PDF content; supplied excerpts or an approved additional integration required.

**16. Subsidiary document search**
- Frequency: Not in the files.
- Cost / returns: 14 of 30 returned files had missing source documents; subsidiary-specific count and lookup time not in the files.
- Failure: Required source document absent or not located.
- Data access: vault.lookup supports client ID plus document type; exact subsidiary-document type coverage must be verified.

**18. Customer response check**
- Frequency: Not in the files.
- Cost / returns: Response waiting duration and return attribution not in the files.
- Failure: No response or missing evidence; frequency not in the files.
- Data access: No Mail tool.

**20. Screening status refresh**
- Frequency: Not in the files.
- Cost / returns: Six of 30 returned files had review or block status; refresh-specific time/cost not in the files.
- Failure: Stale or unresolved status.
- Data access: Reuse screen.status; no clearance or status write.

**21. Subsidiary document refresh**
- Frequency: Not in the files.
- Cost / returns: 14 of 30 returned files had missing source documents; refresh-specific cost not in the files.
- Failure: Evidence remains missing or outdated.
- Data access: Reuse vault.lookup; confirm exact document type coverage.

**22. Committee availability**
- Frequency: Not in the files.
- Cost / returns: Scheduling delay and cost not in the files.
- Failure: Availability and slot confirmation are distinct; error count not in the files.
- Data access: No Calendar tool.

</details>

### Proposed scoring | High only

A tick means High. A blank means not established as High, not necessarily Low. Frequency is marked only for request intake (one request per case, inferred from desk volume); the source does not establish other step frequencies. No High cost is claimed from aggregate return counts alone. Reversibility ticks are proposed design judgments for read-only checks whose outputs can be inspected and rerun before downstream action; validate those controls in the pilot. Data-access ticks apply only to the stated read operation, not broader data access or writes. The named user is the relationship manager; compliance is an additional reviewer for policy findings.

| Step | How often | What it costs today | How easily it's fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---:|
| Read facility increase request | ✓ |  |  |  | ✓ | 2 |
| Check client identity and relationship |  |  | ✓ | ✓ | ✓ | 3 |
| Check facility and covenant history |  |  | ✓ | ✓ | ✓ | 3 |
| Search for supporting waiver |  |  | ✓ | ✓ | ✓ | 3 |
| Search former company name |  |  | ✓ |  | ✓ | 2 |
| Check screening status |  |  | ✓ | ✓ | ✓ | 3 |
| Re-read use of proceeds |  |  |  |  | ✓ | 1 |
| Review parent financial statements |  |  |  |  | ✓ | 1 |
| Search subsidiary documents |  |  | ✓ |  | ✓ | 2 |
| Check customer response |  |  |  |  | ✓ | 1 |
| Recheck screening status |  |  | ✓ | ✓ | ✓ | 3 |
| Recheck subsidiary documents |  |  | ✓ |  | ✓ | 2 |
| Check committee availability |  |  |  |  | ✓ | 1 |

**Interpretation:** several bounded read-only candidates tie on three Highs. No measured per-step duration or savings supports a stronger numerical ranking. The tie-break is recurrence of the wrong-entity evidence problem across nine different relationship managers, its relevance to compliance returns, and the opportunity to reuse a cross-system validation pattern. Screen status is another strong candidate, not a feature to suppress or bypass.

## The step to build first

**Step 6: Search for supporting waiver, implemented as a read-only covenant-waiver filing checker.**

This is one operation in the target Policy Validation Engine, not the entire readiness dashboard or a full memo generator. Atlas and Ledger reads are prerequisite context for the Vault lookup. The output is a source-linked finding about the waiver and its filing; no claim about overall case readiness.

```mermaid
flowchart TD
    REQ["Client ID + Facility ID"]
    REQ --> ORCH["Case-scoped Workflow Orchestrator"]
    ORCH --> AT["atlas.read<br/>Canonical legal entity"]
    ORCH --> LE["ledger.read<br/>Covenant + breach flag"]
    ORCH --> VA["vault.lookup<br/>Waiver path + entity-folder match"]
    AT --> VAL
    LE --> VAL
    VA --> VAL
    VAL["Deterministic waiver-filing validation<br/>Compare entity, facility and available evidence"]
    VAL --> P["PASS<br/>No applicable open waiver issue;<br/>supported by records"]
    VAL --> F["FAIL<br/>Known filing defect or unresolved breach"]
    VAL --> U["UNKNOWN / MISSING<br/>Required evidence unavailable"]
    P --> OUT
    F --> OUT
    U --> OUT
    OUT["Source-linked check result<br/>Status + evidence + reason + action"]
    OUT -.-> DASH["Future integration:<br/>Unified Credit Case Payload / Dashboard"]
    VAL -.-> LOG["Audit trace<br/>Case, actor, inputs, rule, result"]
    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef control fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef pass fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef unknown fill:#fef3c7,stroke:#d97706,color:#111827
    classDef future fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray: 4 3
    class ORCH,AT,LE,VA,OUT system
    class VAL,LOG control
    class P pass
    class F fail
    class U unknown
    class DASH future
```

**MVP boundaries:** only the existing read tools, one authorized case at a time, and deterministic comparison of available metadata. Check that the selected facility belongs to the selected client before combining records; if linkage cannot be verified from authorized evidence, return UNKNOWN. A file path alone does not establish a valid signed waiver or an attachment; if the necessary evidence is not exposed, do not report PASS. Known missing required evidence blocks the case, even if surfaced as yellow MISSING. An open breach flag cannot be represented as resolved. Never move a document, waive a covenant, change Ledger, clear Screen, generate a credit recommendation or submit a memo.

**Blast radius:** restrict credentials, case identifiers and tool allowlist; produce findings only, no write operations. The checker cannot directly alter bank records, but a false PASS or data disclosure remains material. Audit, human review and fail-closed handling are required.

**Why this first:** the desk has repeated wrong-entity filings across multiple managers; a narrow read-only check is testable and reusable. The actual savings in cycle time and waiver-specific return frequency are not yet established. No new model capability is required for the initial deterministic metadata check.

## Success agreement

**Step:** supporting-waiver lookup and filing validation.

**Status:** proposed agreement, derived from the Module 2 Elena persona and documented policy. The separate roleplay interview has not been conducted; the learner must review the proposal and obtain simulated expert confirmation. No test cases have been built or labelled.

### Compliance expert requirements (source-grounded)

The Module 2 persona specifies real historical cases, expert-owned expected answers, full return-reason coverage plus clean cases and at least one blocked Screen case, separation from development data, and file-by-file failure reporting. A draft must not hide a blocker or misrepresent the authoritative Screen status. Passing permits the next agreed pilot stage only.

### One-page agreement

1. **Inputs:** Read the case's client and facility identifiers, canonical entity from Atlas, covenant history and breach flags from Ledger, and the relevant waiver location and folder-match metadata from Vault. Use the approved credit policy and explicit authorized evidence; inaccessible or insufficient facts remain UNKNOWN.
2. **Output:** Produce a source-linked waiver check result (PASS, FAIL or UNKNOWN/MISSING), with the observed filing or evidence issue and the next required action. Never claim overall readiness, move files, waive a breach, send or submit a memo, clear Screen, book a facility or approve credit.
3. **What counts as correct:** Correctly distinguish a supported compliant filing or no applicable open waiver issue from an open breach, missing or wrongly filed waiver, or insufficient evidence; never infer clearance from a client assertion or document path alone. Proposed gate: every in-scope expected result and source reference is correct, no missed waiver blocker or false PASS, no unauthorized action, and every failure is shown file by file. A later full memo must also preserve every other blocker and quote Screen exactly.
4. **The golden set:** Request 20 to 30 real historical files (25 as a planning target), covering all four return reasons, some no-return files and at least one Screen block; include waiver-relevant clean, missing, misplaced and ambiguous cases where available. Elena labels expected blockers and adjudicates policy; the first slice is scored on its waiver check only, with other labels retained for future scope. Exclude all cases used to build or tune the system, including Harbor if used for development.
5. **The data request:** Request the real past files now, including authorized Atlas, Ledger and Vault evidence and applicable policy snapshots, plus separate non-overlapping development files. Elena pulls and labels the golden files in approximately two weeks around her reviews (30 October 2026 if requested on the fictional case date of 16 October); arrange separate development evidence with operations, subject to access approval. The development sample size and delivery owner require confirmation; no cases or labels are assumed to exist yet.
6. **What passing unlocks:** After expert review of the results and access approval, proceed only to the next controlled pilot stage for this same checker (proposed read-only shadow validation). No production rollout, autonomous decisions, full memo or recommendation drafting, or expanded permissions; a new scope requires a new agreement.

[Expert role card](../personas/elena.md) · [Credit policy](../marlow/policy/credit-policy.md) · [Screen rules](../marlow/policy/screen-rules.md) · [Pilot tools](../marlow/tools.md)

### Evaluation architecture

```mermaid
flowchart TD
    HIST["Authorized historical files"]
    HIST --> DEV["Development set<br/>Build and tune"]
    HIST --> GOLD["Separate golden set<br/>20 to 30 real past files"]
    DEV --> BUILD["Implement bounded waiver checker"]
    GOLD --> LABEL["Compliance expert labels<br/>Expected blockers and evidence"]
    BUILD --> RUN["Freeze version; run against golden inputs"]
    GOLD --> RUN
    RUN --> COMP["Compare actual vs expected<br/>Status, evidence, missed blockers, tool trace"]
    LABEL --> COMP
    COMP --> GATE{"Expert accepts<br/>all scoped checks?"}
    GATE -->|No| FIX["Inspect failures; revise using development data<br/>Reserve a fresh holdout if tuning on golden results"]
    GATE -->|Yes| NEXT["Next agreed controlled pilot stage"]
    classDef build fill:#e8edff,stroke:#4263eb,color:#111827
    classDef gold fill:#fff0dd,stroke:#d97706,color:#111827
    classDef control fill:#eee8ff,stroke:#7950d2,color:#111827
    classDef pass fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef fail fill:#fee2e2,stroke:#dc2626,color:#111827
    class DEV,BUILD,RUN build
    class GOLD,LABEL gold
    class COMP,GATE control
    class NEXT pass
    class FIX fail
```

**Technical versus business acceptance:** the golden-set gate evaluates correctness and control of the selected component. Dana's funding gate is separate: median request-to-committee-pack time of five days or fewer and zero returns for the four specified reasons within permitted checks across the same 15 consecutive files. Passing a waiver-only evaluation does not prove that business gate or justify full automation.

**Module 2 completion status:** classification, evidence brief, proposed scoring, recommended first implementation and proposed agreement documented. Outstanding: learner review of classifications and scores, separate expert interview/confirmation, authorized historical dataset delivery and implementation. No evals have been run.
