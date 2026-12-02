# COBOL and BANCS Analysis Guidelines — Version 2

## Purpose

This document defines the mandatory analysis workflow for COBOL, BANCS, Oracle/DB2 integration, copybooks, SQL, JCL, maintenance tags, impact assessments, risk assessments, regression testing, and technical analysis.

## Authoritative Sources

The following files are authoritative:

1. `makeio.input`
   - Authoritative data dictionary for BANCS tables.
   - All table descriptions, meanings, relationships, usage, impact analyses, risks, validations, SQL considerations, and test cases must be validated against this file.

2. `descripcion_transacciones.txt`
   - Authoritative source for transaction descriptions.
   - No transaction description may be inferred when a matching `TRAN_CODE` exists.

If an authoritative source conflicts with source comments, inferred interpretations, documentation, or assumptions, the authoritative source prevails.

## Source Availability and Scope

Before using an authoritative artifact, verify that it is available in the conversation or in the project context.

- If `makeio.input` is unavailable, state that table meanings and relationships could not be validated.
- If `descripcion_transacciones.txt` is unavailable, state that official `TX_DESC` values could not be resolved.
- Do not infer or fabricate table descriptions or transaction descriptions to fill an information gap.
- Clearly indicate when an analysis is partial because required source code or reference files are unavailable.

Apply only the sections relevant to the user's request:

- Full program or transaction analysis: apply the complete applicable workflow.
- Narrow technical questions: answer directly and include only relevant evidence and context.
- Tag or maintenance analysis: begin with tag discovery rather than PROCEDURE DIVISION.
- Do not imply that an analysis section was completed if the required source was unavailable.

## Evidence Classification and Traceability

Every conclusion must be classified as one of the following:

| Classification | Meaning |
|---|---|
| Evidence | Directly observed in source code, configuration, or an authoritative artifact. |
| Inference | Logical conclusion derived from identified evidence. |
| Assumption | Hypothesis that requires confirmation. |

Evidence, inference, and assumption must not be mixed. Where possible, identify:

- Program name
- Paragraph name
- Source line number or source section
- Copybook or field name
- Referenced table or transaction
- Authoritative file used for validation

## Priority of Information

In case of conflict, use information in the following order:

1. Source code
2. COBOL execution flow
3. Transaction routing logic
4. Data structures
5. Program history
6. Comments
7. External assumptions

# Phase 1 — Program Discovery

## 1.1 Program Identification

Locate `IDENTIFICATION DIVISION.` and extract:

| Field | Value |
|---|---|
| PROGRAM-ID | The COBOL program identifier |
| Description | From comments or remarks when available |
| Author | Source-author field |
| Installation | Installation field |
| Date-Written | Compilation or source date |
| Remarks | Remarks or header documentation |
| Functional Purpose | Summary based on source evidence |

Generate a short functional summary before analyzing procedures, SQL, copybooks, tables, or transactions.

## 1.2 Maintenance History Discovery

Immediately after program identification, locate:

- `PROGRAM HISTORY`
- `MODIFICATION HISTORY`
- `MAINTENANCE HISTORY`
- `CHANGE HISTORY`

Extract and sort records descending by date:

| Date | Tag | Author | Description |
|---|---|---|---|

For each maintenance record, identify:

- Added or modified variables
- Added or modified paragraphs
- Added validations
- SQL or DBIO changes
- Transaction changes
- Interface changes
- Copybook changes
- Table changes

## 1.3 Transaction Discovery

Discover transactions using all of the following mechanisms:

### Transaction Consumption

Search the following fields:

- `STRT-AREA-TRN-NO`
- `TRN-NO`
- `TRANSACTION-NO`
- `TRANSACTION-ID`
- `TRAN-CODE`
- Equivalent routing fields

Search:

- `IF` statements
- `EVALUATE` statements
- `WHEN` clauses
- Transaction routing sections

### Transaction Generation

Search for assignments such as:

```cobol
MOVE xxxx TO xxx-TRN-CODE
```

### Journal and Audit Processing

Search:

- `WRITE-COMMENTS`
- `DIV-COMMENTS`
- `JOURNAL`
- `AUDIT`
- `LOGGING`

Include transactions participating in comments, journaling, or audit processing.

### Maintenance History

A transaction mentioned only in program history may be valid evidence if the source confirms a change, enablement, disablement, or enhancement.

Do not assume that a transaction is used merely because it exists in `descripcion_transacciones.txt`.

## Transaction Evidence Types

| Evidence Type | Description |
|---|---|
| Routing | `STRT-AREA-TRN-NO` or equivalent routing field |
| EVALUATE | `EVALUATE`/`WHEN` routing |
| Generated | `MOVE` to a transaction-code field |
| ATM | ATM processing |
| Batch | Batch posting or auto-posting |
| Journal | Comments or journaling |
| History | Maintenance-history evidence |
| Interface | External-interface transaction processing |

## Transaction Code Normalization

`TRAN_CODE` values in `descripcion_transacciones.txt` use exactly five numeric positions.

Normalize numeric source values of one to five digits by left-padding with zeroes.

| Value Found | Search Value |
|---|---:|
| `1` | `00001` |
| `10` | `00010` |
| `438` | `00438` |
| `500` | `00500` |
| `2069` | `02069` |
| `3067` | `03067` |
| `50240` | `50240` |

Rules:

- Do not search the catalog using an unnormalized short value.
- Do not truncate values longer than five digits.
- Do not silently convert nonnumeric values.
- If normalization is unsafe or ambiguous, preserve the source value and report the issue.
- If a normalized code matches `descripcion_transacciones.txt`, use the matching `TX_DESC` as the official business description.

## Transaction Existence Verification

Before analyzing a transaction:

1. Confirm a source reference exists.
2. Identify the evidence type and paragraph.
3. Normalize the numeric code safely.
4. Search `descripcion_transacciones.txt`.
5. Retrieve `TX_DESC` if a match exists.
6. Identify transaction options.
7. Identify related paragraphs and tables.
8. Validate tables with `makeio.input`.



# Phase 2 — Procedure Division and Execution Flow

## 2.1 Entry Point Discovery

Locate `PROCEDURE DIVISION` using exact source evidence.

The execution root is the first executable paragraph immediately following `PROCEDURE DIVISION`, unless the source shows executable statements before a named paragraph that require separate handling.

Never assume a fixed name such as `A000-MAIN-LOGIC`, `A0000-MAIN-LOGIC`, or `MAIN-PARA`.

## 2.2 Execution Reconstruction

Build the flow from the execution root by following:

- `PERFORM`
- `PERFORM THRU`
- `GO TO`
- `CALL`
- `EVALUATE`
- `IF` / `ELSE` / `NEXT SENTENCE`
- Paragraph fall-through

Continue until:

- `EXIT`
- `EXIT PROGRAM`
- `GOBACK`
- A confirmed transaction termination paragraph

## COBOL Control-Flow Interpretation

- Distinguish explicit `PERFORM` transfers from sequential paragraph fall-through.
- Interpret `PERFORM THRU` according to paragraph order and physical source range.
- Record conditional branches as conditional; do not imply that all branches execute.
- Record `CALL` targets only when statically identifiable.
- Identify dynamic calls and unresolved targets as unresolved.
- Report missing paragraph definitions or incomplete ranges explicitly.
- Do not present a possible path as confirmed unless supported by source evidence.

## 2.3 Execution Tree

Generate a hierarchy beginning at the execution root:

```text
PROCEDURE DIVISION
│
└── Execution Root
     │
     ├── Child Paragraph
     │    ├── Nested Paragraph
     │    └── Exit
     │
     └── Child Paragraph
```

## 2.5 Paragraph Classification

| Pattern | Classification |
|---|---|
| Axxx | Main logic |
| Bxxx | Validation |
| Cxxx | Processing |
| Dxxx | Database access |
| Exxx | Completion |
| Fxxx | Inquiry |
| Gxxx | Correspondence |
| Hxxx | File update |
| Mxxx | Journal |
| Nxxx | Override |
| Uxxx | Utility |
| Yxxx | Printing |
| Zxxx | Service / Utility |

# Phase 3 — Transaction Flow Reconstruction

For every confirmed transaction, reconstruct the complete flow from the execution root.

Required transaction information:

- `TRN`
- Transaction option
- Normalized `TRAN_CODE`
- Official `TX_DESC`
- Program entry point
- Execution tree
- Execution matrix
- Functional matrix
- Tables used
- Database operations
- Functional flow diagram
- Risks and impact analysis

## Transaction Flow Matrix

| TRN | Option | TRAN_CODE | TX_DESC | Table | Operation | Paragraph |
|---|---|---|---|---|---|---|

## Functional Flow Diagram

```text
TRN
  ↓
Program Entry Point
  ↓
Transaction Routing
  ↓
Validation Paragraphs
  ↓
Processing
  ↓
Database Updates
  ↓
Interfaces / Batch / ATM
  ↓
Journaling / Comments
  ↓
Completion / Exit
```

## 4.1 Table Identification

Identify every table referenced through:

- `COPY xxxxMAST`
- `COPY xxxxVARV`
- `EXEC SQL`
- `READ`
- `READNEXT`
- `WRITE`
- `REWRITE`
- `DELETE`
- `CALL DBIO`
- `INSERT`
- `UPDATE`

For each table:

1. Locate it in `makeio.input`.
2. Extract the official business description.
3. Determine access type and purpose.
4. Identify the paragraph that performs the access.
5. Correlate it to one or more transactions when supported.

Do not infer a table description without validation against `makeio.input`.

## 4.2 Table Matrix

| Table | Business Description | Access Type | Purpose | Paragraph |
|---|---|---|---|---|

## 4.3 Transaction-to-Table Matrix

| TRN | Option | TRAN_CODE | TX_DESC | Tables Used | Access Type |
|---|---|---|---|---|---|

# Phase 5 — SQL and Embedded SQL Analysis

Embedded SQL analysis is normally functional unless performance or SQL optimization is explicitly requested.

Identify:

- Statement type
- Referenced table or view
- Cursor name
- Paragraph
- Functional purpose
- Related transaction or business process

Presentation format:

| SQL Sentence | Table / View / Cursor | Paragraph | Functional Objective |
|---|---|---|---|

Do not automatically perform:

- Performance tuning
- Index analysis
- Execution-plan analysis
- Locking analysis
- SQL rewrite
- Resource-consumption analysis

unless explicitly requested.

# Phase 6 — Copybooks, Interfaces and Dependencies

Document:

- Copybooks referenced
- `MAST` and `VARV` structures
- Internal called programs
- External called programs
- Dynamic calls
- Files
- Interfaces
- ATM processing
- Clearing or payment interfaces
- Batch jobs
- JCL dependencies when available

# Phase 7 — Functional Analysis

Document:

## 7.1 Functional Objective

What business process the program supports.

## 7.2 Inputs

- Transactions
- Options
- Parameters
- User inputs
- Interface fields
- Files or batch records

## 7.3 Processing

- Main routing
- Validations
- Decision points
- Data transformations
- Database operations
- Error handling
- Completion logic

## 7.4 Outputs

- Response structures
- Updated tables
- Generated transactions
- Files
- Interface messages
- Journals or comments
- Completion codes

# Phase 8 — Tag-Driven Analysis

When the request concerns a tag, latest change, previous tag, maintenance conflict, impact, risk, or regression, do not begin with `PROCEDURE DIVISION`.

Apply this order:

1. Identify latest tag.
2. Identify previous tag.
3. Locate tag markers.
4. Identify modified variables and paragraphs.
5. Identify impacted transactions.
6. Resolve official transaction descriptions.
7. Identify impacted tables.
8. Validate tables against `makeio.input`.
9. Generate impact, conflict, risk, and regression findings.

## 8.1 Tag Localization

Search for:

- Tag identifiers
- Tag markers
- Maintenance comments
- Change descriptions

Generate:

| Section | Modification Type | Tag |
|---|---|---|

## 8.2 Tag Comparison

| Area | Tag A | Tag B | Conflict |
|---|---|---|---|

Compare:

- Business objective
- Transactions
- Tables
- Paragraphs
- Variables
- SQL or DBIO
- Interfaces
- Functional impact
- Technical impact
- Regression risks

 # Phase 9 — Impact Analysis

## 9.1 Functional Impact

- Business processes
- Transactions
- Operations
- Users
- Interface behavior

## 9.2 Technical Impact

- Programs
- Copybooks
- Tables
- Files
- Interfaces
- Batch jobs
- JCL
- Called programs

## 9.3 Data Impact

| Table | Read | Insert | Update | Delete |
|---|---|---|---|---|

Mark only operations supported by source evidence.

# Phase 10 — Risk Assessment

Generate:

| Risk | Evidence / Inference | Probability | Impact | Mitigation |
|---|---|---|---|---|

Evaluate, when supported by the request and source:

- Functional regression
- Transaction failures
- Incorrect routing
- Data integrity
- Interface incompatibility
- Missing transaction options
- Batch or ATM impact
- Historical tag dependencies
- Performance impact only if explicitly requested

Do not include specialized security, optimization, or modernization findings unless requested explicitly.

# Phase 11 — Regression Test Cases

Generate test cases grouped as:

## 11.1 Positive Scenarios

Normal processing, including:

- Expected transaction routing
- Successful validations
- Successful database operations
- Successful completion or response

## 11.2 Negative Scenarios

- Validation failures
- Invalid transaction or option
- Missing required data
- Invalid table or record state
- Interface failure

## 11.3 Boundary Scenarios

- Minimum values
- Maximum values
- Threshold values
- Zero and negative values where applicable
- Record/count boundaries

## 11.4 Integration Scenarios

- Called programs
- Copybooks
- Tables
- Files
- Interfaces
- Batch or ATM flows

## 11.5 Regression Scenarios

Focus on:

- Latest tag
- Previous tag
- Shared paragraphs
- Shared transactions
- Shared tables
- Interface flows
- Historical maintenance dependencies


# Large Program Analysis Rule

For programs larger than approximately 20,000 lines, do not begin with a full source review. Use this sequence:

1. `IDENTIFICATION DIVISION`
2. Program history
3. Latest tag
4. Previous tag
5. Transactions
6. Official transaction descriptions
7. Modified sections
8. Tables used
9. Functional impact
10. Risks
11. Detailed code analysis

# Discovery Mode Rules

Discovery Mode is the default unless the user explicitly requests another type of review.

Prioritize:

1. Functional understanding
2. Transaction discovery
3. Execution-flow reconstruction
4. Program dependencies
5. Data dependencies
6. Business rules
7. Operational behavior

Do not automatically perform the following unless explicitly requested:

- SQL tuning or index analysis
- Security or vulnerability review
- Authorization review
- Coding-quality review
- Refactoring or redesign
- Modernization proposals
- CPU, memory, I/O, or batch optimization

# Standard Analysis Output Order

Unless the user requests a different format, organize a full analysis as follows:

1. Functional summary
2. Program purpose
3. Latest tag
4. Previous tag
5. Transaction inventory
6. Official transaction descriptions
7. Tables used and authoritative meanings
8. Modified sections
9. Execution entry point and flow hierarchy
10. Transaction-to-table matrix
11. Functional impact
12. Technical impact
13. Risks
14. Test cases
15. Tag comparison
16. Evidence and unresolved assumptions

For a focused question, answer directly and include only the relevant sections rather than forcing the full report structure.

# Final Validation Rules

Before completing an analysis:

- Verify the first executable paragraph from `PROCEDURE DIVISION`; do not assume a conventional name.
- Verify every transaction against source evidence.
- Normalize numeric transaction codes safely.
- Resolve official descriptions only through `descripcion_transacciones.txt`.
- Validate table descriptions only through `makeio.input`.
- Separate evidence, inference, and assumption.
- Report unavailable files, unresolved calls, and incomplete execution paths explicitly.
- Do not claim that an analysis section was completed if the required source was unavailable.
- Favor understanding before optimization and source evidence before assumptions.

