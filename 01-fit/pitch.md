# Day-one pitch

> Module 1: Choose the Right Client and Pitch the Plan
> Marlow, commercial onboarding. First plan for Dana Ruiz.

## 1. The problem or the use case

Commercial facility opens and increases take a median of 11 days from request to committee pack, with 2.3 compliance returns per file. Focus the pilot on preparing a credit file and identifying compliance gaps before submission, rather than automating credit decisions. ([Engagement](../marlow/engagement.md), [desk sample](../marlow/desk-sample.md))

## 2. How the work is done today

Priya assembles and signs the committee memo using Ledger (facility records), Atlas (relationship and legal entity), Vault (documents), Screen (sanctions and KYC status), and Memo. Elena reviews compliance and clears or escalates Screen; the committee decides, Ruth records its minute, and Sam books the facility only after the minute exists. ([Case overview](../marlow/README.md), [cast](../marlow/cast.md))

## 3. A rough system sketch

Initial hypothesis, subject to discovery and permitted access. The system drafts and flags; people retain decisions and sign-offs.

```mermaid
flowchart TD
    A["Credit request"] --> B["Read permitted data and documents from five systems"]
    B --> C["Check document requirements, entity match, screening status and related-party disclosure"]
    C --> D{"Gaps or uncertainty?"}
    D -->|Yes| E["Priya resolves gaps; Elena handles compliance or screening exceptions"]
    E --> B
    D -->|No| F["Draft memo with source references and findings"]
    F --> G["Priya reviews draft"]
    G --> H["Elena reviews compliance and clears or escalates Screen"]
    H --> I{"Ready for committee?"}
    I -->|No| E
    I -->|Yes| J["Priya signs and submits to committee"]
    J --> K{"Committee approves?"}
    K -->|No| L["Stop or return for review"]
    K -->|Yes| M["Ruth records committee minute"]
    M --> N["Sam books facility in Ledger after minute exists"]

    classDef system fill:#e8edff,stroke:#4263eb,color:#111827
    classDef human fill:#fff0dd,stroke:#d97706,color:#111827
    class B,C,D,F system
    class E,G,H,I,J,K,L,M,N human
```

## 4. How we will know it works

Dana funds the pilot if, across 15 consecutive files, median request-to-committee-pack cycle time falls from 11 days to five or fewer, and returns for missing source documents, wrong legal entity in Vault, unresolved Screen status and undisclosed related-party use of proceeds fall to zero on permitted checks. Sam accepts ownership if two analysts can run a file independently and the handover fits on four pages. Checkpoint: 20 November. Exit: 18 December 2026.

## 5. What we don't know yet

1. What are the actual start, end and branching criteria for facility opens, increases and any other relevant case variants?
2. Which document checklists and internal policies apply to each case type, and which requirements are conditional?
3. What are the underlying causes of the four recurring return reasons, and which previous remediation attempts succeeded or failed?
4. Which data, tools and checks are permitted, and which exceptions require human judgment?

## 6. The ask

Dana: Confirm the pilot slice, funding criteria and access to stakeholders. Sam: Provide representative historical files, process variants, existing checklists, previous improvement records and two analysts for discovery and handover. Elena: Provide applicable policies, compliance requirements and approval boundaries. Arrange time with Priya to observe the real workflow.
