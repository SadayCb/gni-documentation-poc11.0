# LOAN_TRANCHE_API — Business Workflows

[← Back to Overview](README.md)

These diagrams represent source-observed paths within selected public methods and their private helpers. External service behavior and global scheduler order are not established by this package. They are not runtime test results.

## Tranche creation and merge

Entry point: [create_tranche](api-reference.md#create-tranche).

```mermaid
flowchart TD
  A["Load contract, base plan and tranche parameters"] --> B{"Immediate merge configured?"}
  B -->|Yes| C{"Existing self-linked main tranche?"}
  C -->|Yes| D["Snapshot destination; apply signed history"]
  D --> E["Regenerate destination plan if enabled"]
  C -->|No| F["Derive new tranche dates and association"]
  E --> F
  B -->|No| F
  F --> G["Insert new tranche and initial history"]
  G --> H{"MERGE_TYPE = TRANCHE?"}
  H -->|Yes| I["Return"]
  H -->|No| J{"Plan enabled?"}
  J -->|Yes| K["Generate and insert initial plan"]
  J -->|No| I
  K --> I
```

The OAPI wrapper [do_create_tranche](api-reference.md#do-create-tranche) stages KRD2204 and delegates validation/execution. [do_merge_tranche](api-reference.md#do-merge-tranche) separately selects eligible deferred merges, snapshots source/destination, moves signed amounts and consolidates plans. No explicit commit in the lower-level create/merge wrappers.

## Deferred plan creation

Entry point: [do_payment_plan_creation](api-reference.md#do-payment-plan-creation).

```mermaid
flowchart TD
  A["Select plan-disabled tranche by configured date rule"] --> B["Register EOD and snapshot master / plan"]
  B --> C["Derive first payment date; enable plan"]
  C --> D["Record tranche history; normalize schedule settings"]
  D --> E{"Regular principal positive?"}
  E -->|Yes| F["Generate schedule; optional BY_RANGE invoice"]
  E -->|No| G["Construct temporary zero-principal row"]
  F --> H["Insert mapped MAIN and INT rows"]
  G --> H
  H --> I["Finalize metadata and loan history"]
  I --> J["COMMIT selected tranche"]
```

Selection uses the configured creation rule and next-working-day boundary. The per-tranche exception invokes R without an explicit local rollback; previous commits remain.

## Schedule conversion

Entry point: [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion).

```mermaid
flowchart TD
  A["Select active loan with pending conversion"] --> B["Resolve target schedule and register mapped changes"]
  B --> C["Select positive self-linked main tranches"]
  C --> D["Snapshot tranche and schedule"]
  D --> E["Generate combined regular / overdue principal plan"]
  E --> F["Close existing mapped MAIN rows across document"]
  F --> G["Insert new rows with first-installment correction"]
  G --> H["MERGE remaining-principal values"]
  H --> I["Tranche history, finalize mapped changes, loan history"]
```

The closure update is document-wide, not tranche-specific. Finalization and loan history are inside the tranche loop. Final plan control is commented out; no explicit commit/rollback.

## Payment allocation

Entry point: [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list).

```mermaid
flowchart TD
  A["Supplied loan-account list"] --> B{"NULL or empty?"}
  B -->|Yes| C["LOAN_API standard allocator"]
  B -->|No| D["Use supplied records"]
  C --> E["Reset global schedule markers"]
  D --> E
  E --> F["Select scheduled and balance-derived candidates"]
  F --> G["Sort by seven priority keys"]
  G --> H["Assign positive payments; mark future MAIN"]
  H --> I["Aggregate by account, routing, plan and tranche"]
  I --> J["Append grouped results and partner-principal rows"]
```

See [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) for exact priority and candidate predicates. The wrapper does not use P_TRANCHE_NO and neither routine independently asserts full allocation.

## Operation application

Entry point: [do_tranche_operation](api-reference.md#do-tranche-operation).

```mermaid
flowchart TD
  A["Load contract and base plan"] --> B{"Process"}
  B -->|ALLOCATE| C["Validate supplied account amounts and types"]
  C --> D["Generate account allocations"]
  D --> E["Derive tranche totals and schedule-update flag"]
  B -->|PAYMENT| F["Select supplied or special-operation tranches"]
  F --> G["Snapshot master and plan"]
  G --> H["Private UPDATE_PAYMENT_PLAN if enabled"]
  H --> I["Pivot payment amounts into signed deltas"]
  I --> J["Create tranche history unless WOFF"]
  E --> K["Clear allocation globals"]
  J --> K
```

PAYMENT is a mutating stage; ALLOCATE primarily returns collections. The private plan helper supports settlement, regeneration, recalculation and WOFF/UN_WOFF mapping. The outer exception cleans allocation globals and re-raises; no explicit local commit or posting.

## Overdue and transit

Entry point: [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation).

```mermaid
flowchart TD
  A["Prepare MAIN and INT transition queue"] --> B["COMMIT preparation"]
  B --> C["Select document / operation groups"]
  C --> D["Snapshot queued tranches; create account if needed"]
  D --> E["Map account types; update source / destination plans"]
  E --> F["Post loan journals and record history"]
  F --> G["Apply tranche movement history"]
  G --> H["Correct overdue amount before maturity"]
  H --> I["Tranche plan control and group COMMIT"]
  D -. "Exception" .-> X["ROLLBACK and log batch error"]
  I --> Y["Final batch-error checks"]
  X --> Y
```

Classification uses [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type). [ovd_amount_correction](api-reference.md#ovd-amount-correction) can move principal between regular and overdue buckets and adjust installments. Prior successful groups and queue preparation survive a later rollback.

## Interest and penalty calculation

Entry point: [do_int_calculation](api-reference.md#do-int-calculation).

```mermaid
flowchart TD
  A["Select eligible loan and tranche"] --> B["Determine calculation dates, rates and stops"]
  B --> C["Compute ordinary, transit, overdue and penalty amounts"]
  C --> D["Apply residual treatment and due-day plan posting"]
  D --> E["Record tranche history and metadata"]
  E --> F["Correct daily loan penalty limits across tranches"]
  F --> G["Build loan-level journal and finalize metadata"]
  G --> H["Post and create loan history if entries exist"]
  H --> I["Plan control and per-loan COMMIT"]
  B -. "Loan exception" .-> X["ROLLBACK and log batch error"]
  I --> Y["Final batch-error check"]
  X --> Y
```

The distinct [BY_RANGE path](api-reference.md#do-int-calculation-by-range) selects a configured charge from exposure, updates the main tranche invoice and delegates accounting; it has no explicit commit. The private PEN_MAIN_CORRECTION uses rounded coefficients and a last-tranche remainder.

## Reversal

Entry point: [do_delete_operation](api-reference.md#do-delete-operation).

```mermaid
flowchart TD
  A["Original operation FID"] --> B["Restore distinct plan snapshot pairs"]
  B --> C["Restore master snapshot records"]
  C --> D["Read INT_CALCULATION history for FID"]
  D --> E["Apply negated movement through D-mode history"]
  E --> F["DELETE_TRANCHE by FID"]
```

The secondary plan-restore branch is inactive because its flag starts TRUE. Master restoration and interest movement reversal are not mutually exclusive in this code. [delete_tranche](api-reference.md#delete-tranche) removes plan/master by tranche number and history/category by operation FID. No local journal reversal or explicit commit/rollback.

## Plan validation

Entry point: [get_plan_error](api-reference.md#get-plan-error).

```mermaid
flowchart TD
  A["Load contract and schedule configuration"] --> B["Reconcile tranche history against master"]
  B --> C["Reconcile loan accounting against tranche totals"]
  C --> D{"ALL / SHORT / AFTER_INT_CALC?"}
  D -->|No| H["Return diagnostics or NULL"]
  D -->|Yes| E["Check status mapping and outstanding plans"]
  E --> F{"Projection enabled and BY_RATIO?"}
  F -->|Yes| G["Check corresponding principal and projected interest"]
  F -->|No| H
  G --> H
  H --> I["DO_PLAN_CONTROL invokes R for non-NULL"]
```

KR_STATUS A returns before the reconciliations. The projection-disable flag is shared across tranches. E-013 has two meanings; E-005 is inactive. The checker returns SQLERRM on caught exceptions. The control wrapper has no local exemption-table lookup.

[← Back to Overview](README.md)
