# LOAN_TRANCHE_API — Data Model & Database Access Register

[← Back to Overview](README.md)

## Coverage and interpretation

The supplied current 6,493-line Body was scanned across all **27 public bodies (18 procedures, 9 functions)** and five top-level private helpers. This selected lexical register contains **30 named object candidates** with active references. It is not Oracle metadata or a complete SQL parser. Comments and string literals are excluded; dynamic SQL, delegated writes, triggers, synonyms and underlying view objects require separate review.

R = detected FROM/JOIN or comma join; I = INSERT; U = UPDATE; D = DELETE; M = MERGE; Ref = named reference without a recognized direct SQL verb (including declarations or unrecognized query syntax). GAIA-qualified and unqualified names are grouped. Codes are possible direct operations, not unconditional runtime effects. Nested helper code is included with its containing method.

## Object-to-method register

| Object | Role | Active references / access |
|---|---|---|
| `CS_ACCOUNT` | Loan accounting balances and posting coordinates | [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `CREATE_SCHEDULE_PARAMETRS` | Request record type for schedule changes | [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (Ref); [do_tranche_operation](api-reference.md#do-tranche-operation) (Ref) |
| `DUAL` | Oracle one-row query source | [do_int_calculation](api-reference.md#do-int-calculation) (R); [create_tranche](api-reference.md#create-tranche) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `EOD_PROGRAMS_EXCEPTION` | Source-observed configuration or supporting object | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `GLBL_TRANSACTION` | Source-observed configuration or supporting object | [ovd_amount_correction](api-reference.md#ovd-amount-correction) (Ref); [do_create_tranche](api-reference.md#do-create-tranche) (R); [do_int_calculation](api-reference.md#do-int-calculation) (Ref) |
| `GL_SEGMENT_DEFINE` | Source-observed configuration or supporting object | [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `KRD_ODEME_PLAN` | Base repayment header | [do_payment_plan_creation](api-reference.md#do-payment-plan-creation), [do_tranche_operation](api-reference.md#do-tranche-operation) via GET_LOAN_SCHE_INFO (R); [do_merge_tranche](api-reference.md#do-merge-tranche) (R); [create_tranche](api-reference.md#create-tranche) (R); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) (Ref); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `KRD_TEKLIF_DETAY` | Contract state, rate and product | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_create_tranche](api-reference.md#do-create-tranche) (R); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_loan_info](api-reference.md#get-loan-info) (R); [do_merge_tranche](api-reference.md#do-merge-tranche) (R); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `KRD_TESIS` | Facility/account data | [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R) |
| `LOAN_ACC_TYPES_PR` | Source-observed configuration or supporting object | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R); [get_pen_info_for_calc](api-reference.md#get-pen-info-for-calc) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_Annuity_Amount](api-reference.md#get-annuity-amount) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) (R); [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_ACC_TYPE_MAPPING` | Source-observed configuration or supporting object | [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_CATEGORY` | Operation-linked category data | [delete_tranche](api-reference.md#delete-tranche) (D) |
| `LOAN_INT_CALC_PARAMETERS` | Source-observed configuration or supporting object | [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_OVERDUE_MAPPING` | Source-observed configuration or supporting object | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R) |
| `LOAN_SCHEDULE_TYPES` | Source-observed configuration or supporting object | [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_SCHEDULE_UPDATE_TYPES` | Source-observed configuration or supporting object | [do_tranche_operation](api-reference.md#do-tranche-operation) (R) |
| `LOAN_STOP_RATIO_INFO` | Source-observed configuration or supporting object | [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `LOAN_TEMPORARY_PAYMENT_PLAN` | Plan-replacement workspace | [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R/I/U/D) |
| `LOAN_TRANCHE_INFO` | Tranche master, dates and ten balance buckets | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [do_int_calculation](api-reference.md#do-int-calculation) via PEN_MAIN_CORRECTION (U); [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [create_tranche_history](api-reference.md#create-tranche-history) (U); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (R/U); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (Ref); [do_int_calculation](api-reference.md#do-int-calculation) (R); [apex_krd2204_2_view](api-reference.md#apex-krd2204-2-view) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via APEX_KRD2204_2_PIVOT_VIEW (Ref); [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [do_merge_tranche](api-reference.md#do-merge-tranche) (R); [create_tranche](api-reference.md#create-tranche) (R/I); [delete_tranche](api-reference.md#delete-tranche) (D); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) (R/U); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R/U); [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R); [do_tranche_operation](api-reference.md#do-tranche-operation) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_TRANCHE_INFO_LOG` | Master snapshots | [table_log_operation](api-reference.md#table-log-operation) (R/I); [do_delete_operation](api-reference.md#do-delete-operation) (R) |
| `LOAN_TRANCHE_OPERATION_HISTORY` | Signed tranche movements | [do_int_calculation](api-reference.md#do-int-calculation) via PEN_MAIN_CORRECTION (R/U); [create_tranche_history](api-reference.md#create-tranche-history) (I/D); [do_int_calculation](api-reference.md#do-int-calculation) (R); [create_tranche](api-reference.md#create-tranche) (I); [delete_tranche](api-reference.md#delete-tranche) (D); [do_delete_operation](api-reference.md#do-delete-operation) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_TRANCHE_OVERDUE_TRANSIT_QUEUE` | Prepared transition movements | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R/I/D); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R) |
| `LOAN_TRANCHE_PARAMETERS` | Creation, term and merge configuration | [create_tranche](api-reference.md#create-tranche) (R) |
| `LOAN_TRANCHE_PAYMENT_PLAN` | Scheduled and settled installments | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R/I/U); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) (I/U); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R/I/U); [get_pen_info_for_calc](api-reference.md#get-pen-info-for-calc) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_Annuity_Amount](api-reference.md#get-annuity-amount) (R); [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [do_merge_tranche](api-reference.md#do-merge-tranche) (R/I/U/D); [create_tranche](api-reference.md#create-tranche) (R/I/U/D); [delete_tranche](api-reference.md#delete-tranche) (D); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) (I); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R/I/U/M); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) (R); [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R/I/D); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_Pym_Startdate](api-reference.md#get-pym-startdate) (R); [get_plan_error](api-reference.md#get-plan-error) (R) |
| `LOAN_TRANCHE_PAYMENT_PLAN_LOG` | Plan snapshots | [table_log_operation](api-reference.md#table-log-operation) (R/I); [do_delete_operation](api-reference.md#do-delete-operation) (R) |
| `LOAN_TRANCHE_PERIODS` | Configured date rules | [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) (Ref); [calculate_date](api-reference.md#calculate-date) (R) |
| `LOAN_TRANCHE_TYPES` | Allocation priority | [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) (R) |
| `ODEME_PLAN_TMP` | Generated installment workspace | [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_merge_tranche](api-reference.md#do-merge-tranche) (R); [create_tranche](api-reference.md#create-tranche) (R); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) (R/I/D); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN (R/D) |
| `PKRD_ODETIP_PR` | Source-observed configuration or supporting object | [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R) |
| `PKRD_TURKOD_PR` | Source-observed configuration or supporting object | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [ovd_amount_correction](api-reference.md#ovd-amount-correction) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R) |

## Logical relationships

```mermaid
flowchart LR
  L["KRD_TEKLIF_DETAY"] -->|"SENED_NO / DOC_NO"| T["LOAN_TRANCHE_INFO"]
  T -->|"DOC_NO / TRANCHE_NO"| P["LOAN_TRANCHE_PAYMENT_PLAN"]
  T -->|"TRANCHE_NO"| H["LOAN_TRANCHE_OPERATION_HISTORY"]
  T --> S["LOAN_TRANCHE_INFO_LOG"]
  P --> Q["LOAN_TRANCHE_PAYMENT_PLAN_LOG"]
  F["GLBL_TRANSACTION"] -->|"TX_FID"| H
  A["CS_ACCOUNT"] -. "Loan-wide reconciliation" .-> T
```

The associations are source-observed; physical keys, cardinalities and constraints are not verified.

## Mutation and recovery boundaries

| Area | Source-observed effect |
|---|---|
| Creation and merge | [create_tranche](api-reference.md#create-tranche); [do_merge_tranche](api-reference.md#do-merge-tranche): live balances, history, plan generation and snapshots |
| History | [create_tranche_history](api-reference.md#create-tranche-history): I/U insert, D deletes, signed balance changes in all modes |
| Snapshot | [table_log_operation](api-reference.md#table-log-operation): delete scoped live rows and restore explicit columns; absent snapshot not independently rejected; plan FID and grace flag not explicitly restored |
| Payment | [do_tranche_operation](api-reference.md#do-tranche-operation): private helper replaces current tranche plan from document-scoped temporary rows, then history applies signed movements |
| Interest and transit | [do_int_calculation](api-reference.md#do-int-calculation); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation): tranche history and loan-level accounting delegates |
| Reversal | [do_delete_operation](api-reference.md#do-delete-operation): restore logs, negate interest-history movements, then [delete_tranche](api-reference.md#delete-tranche) by operation FID |
| Control | [get_plan_error](api-reference.md#get-plan-error): compare master/history, accounting/tranche totals and plan balances; no direct repairs |

## Target database checks

```sql
SELECT owner, object_name, object_type, status
FROM all_objects
WHERE owner = :schema_name
  AND object_name IN ('LOAN_TRANCHE_INFO',
                      'LOAN_TRANCHE_PAYMENT_PLAN',
                      'LOAN_TRANCHE_OPERATION_HISTORY',
                      'LOAN_TRANCHE_INFO_LOG',
                      'LOAN_TRANCHE_PAYMENT_PLAN_LOG',
                      'LOAN_TEMPORARY_PAYMENT_PLAN',
                      'ODEME_PLAN_TMP')
ORDER BY object_name, object_type;
```

Use ALL_TAB_COLUMNS, ALL_CONSTRAINTS and ALL_CONS_COLUMNS to verify keys, snapshot positional compatibility and temporary-table isolation. No target database DDL or DML execution was available.

[← Back to Overview](README.md)
