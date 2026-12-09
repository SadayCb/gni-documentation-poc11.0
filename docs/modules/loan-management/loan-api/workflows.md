# LOAN_API — Business Workflows

[← Back to Overview](README.md)

The following diagrams summarize active source-observed orchestration within selected methods. External callers and scheduler-level EOD/SOD order, configuration, and delegated service internals are not established by the supplied package. A diagram is not a runtime test result.

## Workflow index

| Workflow | Entry point |
|---|---|
| [Account creation](#account-creation) | [create_account](api-reference.md#create-account) |
| [Schedule generation](#schedule-generation) | [create_schedule](api-reference.md#create-schedule) |
| [Online credit plan replacement](#online-credit-plan-replacement) | [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) |
| [Automatic payment](#automatic-payment) | [do_Auto_Payment](api-reference.md#do-auto-payment) |
| [Interest accrual](#interest-accrual) | [do_int_calculation](api-reference.md#do-int-calculation) |
| [Overdue and transit](#overdue-and-transit) | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) |
| [Journal creation](#journal-creation) | [create_journal_entries](api-reference.md#create-journal-entries) |
| [History and reversal](#history-and-reversal) | [create_loan_history](api-reference.md#create-loan-history), [do_delete_operation](api-reference.md#do-delete-operation) |
| [Portfolio validation](#portfolio-validation) | [do_loan_control](api-reference.md#do-loan-control-1) |
| [Commission recognition](#commission-recognition) | [do_commission_recognition](api-reference.md#do-commission-recognition) |
| [Closure and overdraft](#closure-and-overdraft) | [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out), [create_overdrafts](api-reference.md#create-overdrafts) |

## Account creation

```mermaid
flowchart TD
    A["Resolve contract, facility and period"] --> B["Configured account types by creation operation"]
    B --> C{"Creation condition true?"}
    C -->|No| N["Skip type"]
    C -->|Yes| D["Resolve GL matrix and currency"]
    D --> E["Validate type and duplicate account"]
    E --> F["Delegate to account service"]
    F --> G["Return created-account record"]
    G --> H["Synchronize facility and contract references"]
```

The condition is dynamic PL/SQL. Reference synchronization occurs when at least one account is created. Account creation is delegated; no explicit commit in the wrapper. See [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix), [get_new_acc](api-reference.md#get-new-acc) and [create_account](api-reference.md#create-account).

## Schedule generation

```mermaid
flowchart TD
    A["Clear document's temporary rows"] --> B["Autonomous request log"]
    B --> C["Validate dates and convention"]
    C --> D["Normalize flow / stop intervals and schedule rules"]
    D --> E{"Schedule 2 with memorandum?"}
    E -->|Yes| F["Try memorandum schedule"]
    F --> G{"Retained rows?"}
    E -->|No| H{"Configured schedule type"}
    G -->|No| H
    H -->|ANNUITY| I["Simulate annuity and adjust on retries"]
    H -->|STANDART| J["Distribute principal and calculate interest"]
    G -->|Yes| K["ODEME_PLAN_TMP"]
    I --> K
    J --> K
    K --> L["Apply principal/interest schedule switches"]
    L --> M{"APEX collection supplied?"}
    M -->|Yes| N["Replace collection members and map rows"]
    M -->|No| O["Return"]
    N --> O
```

The request and error logs commit independently. The active input log does not serialize flow/stop collections or every optional setting; replay is not a snapshot guarantee. Some post-generation UPDATE/SELECT statements are unfiltered by document, so verify workspace isolation. See [get_created_schedule](api-reference.md#get-created-schedule), [get_standart_schedule](api-reference.md#get-standart-schedule), [get_annuity_schedule](api-reference.md#get-annuity-schedule), and [get_special_schedule](api-reference.md#get-special-schedule) (separate workspace, not dispatched here).

## Online credit plan replacement

```mermaid
flowchart TD
    A["Select eligible online block by contract number"] --> B{"Loan type KR?"}
    B -->|No| C["Skip"]
    B -->|Yes| D["Reload global records; allocate FID"]
    D --> E["Snapshot payment plan and finalize metadata"]
    E --> F["Clear temporary rows and generate from next day"]
    F --> G{"Tranche flag Y?"}
    G -->|Yes| H["Invoke R"]
    G -->|No| I["Replace standard plan via temporary plan"]
    I --> J["Update contract and facility dates"]
    J --> K["Register EOD and create UPD_SCHEDULE history"]
    K --> L{"Plan diagnostic?"}
    L -->|Yes| H
    L -->|No| M["Mark online block schedule updated"]
```

The input selector is contract number despite its name. Uses original offer amount, not a refreshed balance. No explicit commit or rollback in the public wrapper; the autonomous schedule request log can survive rollback. See [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan).

## Automatic payment

```mermaid
flowchart TD
    A["LP_PAYMENT / PAYMENT families"] --> B["Pass 1: due; pass 2: eligible debt"]
    B --> C["Select and prioritize by overdue days, amount, date"]
    C --> D["Refresh real payment-account balance"]
    D --> E{"Positive requested amount?"}
    E -->|No| F["Commit candidate"]
    E -->|Yes| G{"Tranche loan?"}
    G -->|Yes| H["Delegate tranche allocation"]
    G -->|No| I["Generate standard allocation list"]
    H --> J["Insert KRD2204 header and detail records"]
    I --> J
    J --> K["Update standard plan when flag N"]
    K --> L["VALIDATE then JUSTDOIT"]
    L --> F
    D -. "Candidate exception" .-> X["ROLLBACK and batch error log"]
    J -. "Candidate exception" .-> X
    L -. "Candidate exception" .-> X
    F --> M["Continue and check batch errors"]
    X --> M
```

The standard allocator applies up to two passes; it does not enforce that all requested funds are allocated. Pass 2 for type 2 may request more than eligible debt; KRD2204 validation governs execution. The EOD/SOD marker is forwarded, not a separate date selector. See [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list), [add_payment_details](api-reference.md#add-payment-details), [do_Auto_Payment](api-reference.md#do-auto-payment).

## Interest accrual

```mermaid
flowchart TD
    A["Prepare grace stop intervals"] --> B["COMMIT preparation"]
    B --> C["Select eligible contracts and accounts"]
    C --> D["Determine EOD/SOD calculation dates"]
    D --> E["Resolve balance, rates and day-count basis"]
    E --> F["Compute interest or penalty; residual operation"]
    F --> G["Accumulate journal amounts and plan effects"]
    G --> H["Post journal / history as applicable"]
    H --> I["Plan control and per-loan COMMIT"]
    C -. "Loan exception" .-> X["ROLLBACK and log batch error"]
    H -. "Loan exception" .-> X
    I --> J["Final batch error check"]
    X --> J
```

See [do_int_calculation](api-reference.md#do-int-calculation) for exact branch eligibility, phase behavior, rate tests, calculation and posting. [loan_int_diff_operation](api-reference.md#loan-int-diff-operation) carries fractional residuals and applies limited plan correction; [post_int_amount_to_plan](api-reference.md#post-int-amount-to-plan) updates qualifying installments. Preparation is committed separately; earlier committed loans survive later failures.

## Overdue and transit

```mermaid
flowchart TD
    A["Prepare MAIN / INT queue"] --> B["COMMIT queue"]
    B --> C["Select document / operation groups"]
    C --> D["Initialize metadata and snapshot schedule"]
    D --> E["Create required accounts if missing"]
    E --> F["Resolve status-specific account mappings"]
    F --> G["Close source installments; update/insert destination"]
    G --> H["Add journal transfers; update grace/access fields"]
    H --> I["POST; finalize metadata; history; plan control"]
    I --> J["COMMIT group"]
    D -. "Group exception" .-> X["ROLLBACK and log batch error"]
    I -. "Group exception" .-> X
    J --> K["Final TRANSIT and OVERDUE error checks"]
    X --> K
```

The queue classification uses [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type). See [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) for source/destination row handling and supplementary calculated transit-interest transfer.

## Journal creation

```mermaid
flowchart TD
    A["Read operation description and voucher query"] --> B{"Query configured?"}
    B -->|No| C["Return"]
    B -->|Yes| D["Extract grouped query rows"]
    D --> E["Map voucher template fields"]
    E --> F["Evaluate configured requirement"]
    F --> G["Collect qualifying debit/credit records"]
    G --> H{"Entries or linked expenses?"}
    H -->|No| C
    H -->|Yes| I["do_journal_entry: stage and create"]
    I --> J{"POST mode and valid returned sequence?"}
    J -->|No| C
    J -->|Yes| K["Delegate posting"]
    K --> L{"Error output zero?"}
    L -->|Yes| M["Transaction CLOSED"]
    L -->|No| N["Transaction ERR"]
```

Configured SQL and requirements are textual/dynamic, not a bind-only interface. See [create_journal_entries](api-reference.md#create-journal-entries), [get_voucher_data_from_query](api-reference.md#get-voucher-data-from-query) and [do_journal_entry](api-reference.md#do-journal-entry). State ERR does not imply an explicit local exception.

## History and reversal

```mermaid
flowchart TD
    A["Clear metadata workspace"] --> B["Capture tags, mapped old/new values and snapshots"]
    B --> C["Finalize mapped changes"]
    C --> D["Create I/U history from posted journals and JSON"]
    D --> E["Close residuals for eligible I-mode movements"]
    F["Delete operation by original FID"] --> G["Check original history and date"]
    G --> H["Delegate tranche reversal and reverse mapped/snapshot updates"]
    H --> I["Reverse posted journals as applicable"]
    I --> J["Set transaction DELETED"]
    J --> K["Mark history D and apply deletion-order control"]
    K --> L["Reopen residuals for D-mode movements"]
    L --> M["Optional plan control"]
```

The forward sequence illustrates metadata-enabled callers, not every operation. I/U both insert; UPDATE_LOAN_HISTORY separately refreshes monetary fields. The reversal path is not a general rollback and does not explicitly commit or roll back. See [table_log_operation](api-reference.md#table-log-operation), [reverse_update](api-reference.md#reverse-update), [do_delete_operation](api-reference.md#do-delete-operation), [create_loan_history](api-reference.md#create-loan-history).

## Portfolio validation

```mermaid
flowchart TD
    A["Coordinator clears LOAN_EOD_CONTROL"] --> B["GNI_UTILITY.RUN_TASK LOAN_CONTROL"]
    B -. "Task dispatch configuration external" .-> C["ROWID worker overload"]
    C --> D["Select nonexempt active loans"]
    D --> E["GET_PLAN_ERROR"]
    E --> F{"Non-NULL diagnostic?"}
    F -->|Yes| G["Insert diagnostic and COMMIT"]
    F -->|No| H["Continue"]
    G --> H
    B --> I["Coordinator counts diagnostic rows"]
    I --> J{"Count positive?"}
    J -->|Yes| K["Invoke R"]
    J -->|No| L["Check inconsistent OV closure"]
```

Single-loan DO_PLAN_CONTROL invokes R for a nonempty diagnostic unless exempt. Worker history filtering uses logical business date while plan check receives the provided reference date. See [get_plan_error](api-reference.md#get-plan-error), [do_loan_control worker](api-reference.md#do-loan-control-2).

## Commission recognition

```mermaid
flowchart TD
    A["Verify configured month-end"] --> B["Reconcile commission plan and account balance"]
    B --> C["Stage due commission"]
    C --> D["Request accounting journal for pending rows"]
    D --> E["Reject negative amount; align commission schedule"]
    E --> F["Mark staging records OK"]
```

The optional document filter applies to initial reconciliation, not all later staging/processing. Posting return code is not separately tested by the wrapper. See [do_commission_recognition](api-reference.md#do-commission-recognition), [do_com_schedule_allignment](api-reference.md#do-com-schedule-allignment).

## Closure and overdraft

```mermaid
flowchart TD
    A["Automatic closure candidate"] --> B{"Matured KX with limit?"}
    B -->|Yes| C["Limit correction journal and history"]
    B -->|No| D{"Selected debt zero?"}
    C --> D
    D -->|Yes| E["Close linked accounts when not already closed"]
    E --> F["Update contract/fund dates and history"]
    F --> G["Record auto-close tracking"]
    D -->|No| H["No loan closure"]
    G --> I["COMMIT selected row"]
    H --> I
```

Collateral-release calls in the auto-close wrapper are commented out. Separate methods handle collateral release, guarantee closure and QN closure. Overdraft creation reconciles old linked accounts, creates one-month contracts through KRD2201, posts transfers and migrates card-account identifiers, with conditional commits. See [do_loan_collateral_out](api-reference.md#do-loan-collateral-out), [do_guarantee_out](api-reference.md#do-guarantee-out), [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close), [create_overdrafts](api-reference.md#create-overdrafts).

[← Back to Overview](README.md)
