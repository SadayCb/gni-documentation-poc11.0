# LOAN_CATEGORY_API — Data Model & Database Access Register

[← Back to Overview](README.md)

## Scope

The complete 9,837-line supplied Body was scanned across 14 public bodies and one private helper. The register covers **38 named source-visible database objects** (GAIA-qualified and unqualified forms grouped), not verified physical tables or constraints. R = detected read; I = insert; U = update; D = delete; Ref = reference without a recognized SQL verb. Dynamic = explicit SQL text in a generated block, not an exhaustive inventory of configured SQL. Comments and quoted text were excluded from the lexical scan, with known dynamic statements added separately. A listed operation is conditional, not a guarantee of execution.

## Object-to-method register

| Object | Role | Source-visible access |
|---|---|---|
| `SP_LOAN_SUB_CATEGORY_PR` | Configured dispatcher | [run_loan_category](api-reference.md#run-loan-category) (R) |
| `LOAN_CATEGORY` | Category history and active state | [apply_court_decision](api-reference.md#apply-court-decision) (R/I); [set_charge_off_status](api-reference.md#set-charge-off-status) (I/U); [set_new_category](api-reference.md#set-new-category) (I/U); private SET_CATEGORY_CLOSE_DATE (see [set_new_category](api-reference.md#set-new-category)) (U) |
| `LOAN_CHARGE_OFF_PARAMETERS` | Charge-off rules and dynamic SQL | [set_charge_off_status](api-reference.md#set-charge-off-status) (R) |
| `LOAN_CHARGE_OFF_LIST` | Same-date charge-off worklist | [set_charge_off_status](api-reference.md#set-charge-off-status) (R; dynamic R/I) |
| `KRD_TEKLIF_DETAY` | Contract status, maturity, product, branch and limit metadata | [apply_court_decision](api-reference.md#apply-court-decision) (R); [set_charge_off_status](api-reference.md#set-charge-off-status) (dynamic R); [collect_payment](api-reference.md#collect-payment) (R); [do_close_operation](api-reference.md#do-close-operation) (R/U; dynamic R); [do_close_loans_ex](api-reference.md#do-close-loans-ex) (U); [fill_acc_tab](api-reference.md#fill-acc-tab) (R) |
| `LOAN_ACCOUNTS` | Loan balance buckets and account coordinates | [apply_court_decision](api-reference.md#apply-court-decision) (R); [collect_payment](api-reference.md#collect-payment) (R) |
| `KRD_TESIS` | Facility payment coordinates | [apply_court_decision](api-reference.md#apply-court-decision) (R); [collect_payment](api-reference.md#collect-payment) (R) |
| `LOAN_COURT_DECISION_LIST` | Decision input and process status | [apply_court_decision](api-reference.md#apply-court-decision) (R/U) |
| `LOAN_COURT_DECISION_ACCOUNTING_INFO` | Independent staged accounting-detail rows | [inst_accounting_data](api-reference.md#inst-accounting-data) (I); [fill_acc_tab](api-reference.md#fill-acc-tab) (R) |
| `SS_KRD22060_0_LOG` | Upload diagnostic/status | [apply_court_decision](api-reference.md#apply-court-decision) (U) |
| `LOAN_OPERATION_HISTORY` | Historical loan movements | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `LOAN_EOD_AUTO_CLOSE_PARAMETERS` | Configured closure query fragments | [do_close_operation](api-reference.md#do-close-operation) (R); [do_close_loans_ex](api-reference.md#do-close-loans-ex) (R) |
| `LOAN_EOD_AUTO_CLOSE` | Closure worklist | [do_close_operation](api-reference.md#do-close-operation) (R/D; dynamic R/I); [do_close_loans_ex](api-reference.md#do-close-loans-ex) (R/U; dynamic I) |
| `LOAN_PAYMENT_COLLECTION_INFO` | Transfer tracking and FID link | [collect_payment](api-reference.md#collect-payment) (R/I/U/D) |
| `LOAN_PAYMENT_COLLECT_TEMP_LIST` | Collection candidates and OP_STATUS | [collect_payment](api-reference.md#collect-payment) (R/I/U/D) |
| `LOAN_CATEGORY_EXCEPTION_LIST` | Product exclusion | [collect_payment](api-reference.md#collect-payment) (R) |
| `CS_ACCOUNT` | Accounting coordinates, signed balances and legacy account IDs | [apply_court_decision](api-reference.md#apply-court-decision) (R); [collect_payment](api-reference.md#collect-payment) (R); [do_close_operation](api-reference.md#do-close-operation) (R; dynamic R) |
| `LOAN_PORTFOLIO` | Portfolio loan type | [is_guaarantee](api-reference.md#is-guaarantee) (R) |
| `GL_JOURNAL_LINES` | Posted journal amounts and NUMBERPACK | [apply_court_decision](api-reference.md#apply-court-decision) (R/U) |
| `GL_ACCOUNT_SUB_BALANCE` | Resolve reserve/expense original-account mapping | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `LOAN_ACC_TYPE_MAPPING` | Normalize movement group | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `LOAN_STOP_RATIO_INFO` | Interest-stop intervals | [apply_court_decision](api-reference.md#apply-court-decision) (I/D) |
| `SS_KRD2204_2_LOG` | Plan/account operation detail | [apply_court_decision](api-reference.md#apply-court-decision) (I) |
| `LOAN_OPERATION_DESC` | Configured plan-control gate | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `SP_ACCOUNT_PR` | Counter account resolution | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `SP_URUN_PR` | Product type | [collect_payment](api-reference.md#collect-payment) (R) |
| `KRD_GUARANTEE_MAIN` | Collateral subtype and valuation | [collect_payment](api-reference.md#collect-payment) (R) |
| `KRD_GUARANTEE_RELATIONS` | Document/collateral link | [collect_payment](api-reference.md#collect-payment) (R) |
| `CARDS_ALL` | Open card account exclusions | [collect_payment](api-reference.md#collect-payment) (R) |
| `LOAN_PAYMENT_PLAN` | Next open scheduled date | [collect_payment](api-reference.md#collect-payment) (R) |
| `DUAL` | Oracle one-row source | [apply_court_decision](api-reference.md#apply-court-decision) (R) |
| `IBS.CREDIT_CONTRACT` | Legacy credit contract | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `IBS.OBJECT_ACCOUNT` | Legacy object/account relationship and category | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `IBS.ACCOUNT` | Legacy account identifier | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `IBS.CREDIT_SETTLEMENT_LINK` | Legacy credit/deposit link | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `IBS.DEPOSIT_CONTRACT` | Legacy payer contract | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `IBS.ACCOUNT_CATEGORY_TYPE` | Legacy account-category match | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |
| `DWMAIN.DARHDOC_DBT@DW2_USERS` | Remote historical accounting movements | [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) (R); [has_payment](api-reference.md#has-payment) (R) |

## Logical associations

```mermaid
flowchart LR
  U["Decision list / input batch"] -->|"CONTRACT_NO / MUKAVELE_NO"| L["Loan contract"]
  L -->|"SENED_NO / DOC_NO"| C["Loan category"]
  L --> H["Loan operation history"]
  L --> S["Interest stop intervals"]
  L --> A["Loan accounts / facility"]
  U -->|"Processing FID"| J["Posted journal lines"]
  J --> K["KRD2204 detail log"]
  L --> W["Closure / collection worklists"]
  I["IBS and DWMAIN"] -.-> H
  F["Independent accounting staging"] -->|"DOC_NO lookup"| L
```

These associations describe source-visible lookup keys and flows, not physical cardinalities or PK/FK constraints. The accounting staging helpers have no active direct call from the court-decision procedure.

## Key mutation and recovery boundaries

| Area | Active behavior |
|---|---|
| Category history | [set_new_category](api-reference.md#set-new-category) closes open rows and inserts; [set_charge_off_status](api-reference.md#set-charge-off-status) updates category 702 even when ended rows match |
| Court decision | [apply_court_decision](api-reference.md#apply-court-decision) snapshots category for open loans, conditionally posts, replaces interest-stop rows, writes detail log and process status; journal/history and plan mutations are also delegated |
| Collection | [collect_payment](api-reference.md#collect-payment) clears global candidate workspace, commits transfer tracking before posting and later links returned FID |
| Closure | [do_close_operation](api-reference.md#do-close-operation) commits PREP deletion, then prepares; RUN consumes worklist without closing marker; [do_close_loans_ex](api-reference.md#do-close-loans-ex) marks CLOSE_DATE |
| Accounting detail | [inst_accounting_data](api-reference.md#inst-accounting-data) inserts and commits; [fill_acc_tab](api-reference.md#fill-acc-tab) reads by FID, requiring unique linked contract |

## Target schema verification

```sql
SELECT owner, object_name, object_type, status
FROM all_objects
WHERE owner = :schema_name
  AND object_name IN ('LOAN_CATEGORY', 'LOAN_COURT_DECISION_LIST',
    'LOAN_COURT_DECISION_ACCOUNTING_INFO', 'LOAN_EOD_AUTO_CLOSE',
    'LOAN_PAYMENT_COLLECTION_INFO', 'LOAN_PAYMENT_COLLECT_TEMP_LIST',
    'LOAN_STOP_RATIO_INFO', 'SS_KRD2204_2_LOG')
ORDER BY object_name, object_type;
```

Inspect ALL_TAB_COLUMNS, ALL_CONSTRAINTS, ALL_CONS_COLUMNS, ALL_TRIGGERS and temporary-table scope. Check remote database links, dynamic query shapes, transaction isolation and account join uniqueness separately. No target database metadata or DML was executed.

[← Back to Overview](README.md)
