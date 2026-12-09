# LOAN_TRANCHE_API — Dependencies & Integration Map

[← Back to Overview](README.md)

## Coverage

All 27 public bodies and five top-level private helpers were scanned. **12 named qualified external components** were detected from a selected list. Qualified references can be calls, globals or type references. Comments and strings are excluded; actual ownership, privileges, version, dynamic and transitive dependencies require database review.

## External qualified component register

| Component | Observed members | Public entry points / private helper |
|---|---|---|
| `APEX_KRD2204_0_API_P` | `DEL_KRD2204_0`, `INS_KRD2204_0` | [do_create_tranche](api-reference.md#do-create-tranche) |
| `APEX_KRD2204_0_COLL_P` | `G_NEW_FID` | [do_create_tranche](api-reference.md#do-create-tranche) |
| `GLBL` | `GETSYSDATE`, `TO_NUMBER#` | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS; [create_tranche_history](api-reference.md#create-tranche-history); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation); [get_pen_info_for_calc](api-reference.md#get-pen-info-for-calc); [do_int_calculation](api-reference.md#do-int-calculation); [get_Annuity_Amount](api-reference.md#get-annuity-amount); [do_merge_tranche](api-reference.md#do-merge-tranche); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount); [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN; [do_tranche_operation](api-reference.md#do-tranche-operation); [get_ovd_date](api-reference.md#get-ovd-date); [get_Pym_Startdate](api-reference.md#get-pym-startdate); [get_plan_error](api-reference.md#get-plan-error); [do_plan_control](api-reference.md#do-plan-control) |
| `GLBL_FAIZ` | `DAYS_BETWEEN2`, `DAY_COUNT_BASIS_NEW` | [do_int_calculation](api-reference.md#do-int-calculation); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion); [get_Pym_Startdate](api-reference.md#get-pym-startdate); [get_plan_error](api-reference.md#get-plan-error) |
| `GLBL_TARIH` | `ONCEKI_ISGUNU`, `SONRAKI_ISGUNU` | [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range); [do_int_calculation](api-reference.md#do-int-calculation); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion); [get_plan_error](api-reference.md#get-plan-error) |
| `GNI_MESSAGE` | `GET_MESSAGE` | [get_loan_info](api-reference.md#get-loan-info); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation), [do_tranche_operation](api-reference.md#do-tranche-operation) via GET_LOAN_SCHE_INFO; [get_Pym_Startdate](api-reference.md#get-pym-startdate) |
| `GNI_UTILITY` | `DELETE_BATCH_ERROR`, `HAS_BATCH_ERROR`, `LOG_BATCH_ERROR` | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation); [do_int_calculation](api-reference.md#do-int-calculation) |
| `KRD2204_0_API` | `DO_SCHEDULE_ALLIGNMENT`, `G_CALLER`, `G_FID`, `G_TXFID`, `INIT_GLOBAL_VARIABLES`, `JUSTDOIT`, `RECALCULATE_INT_PAYMENT_PLAN` | [do_create_tranche](api-reference.md#do-create-tranche); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN; [do_tranche_operation](api-reference.md#do-tranche-operation) |
| `LOAN_API` | `ADD_COLUMN_UPDATE`, `ADD_INFO_REC`, `ADD_INFO_TAB`, `CLEAR_ADDTIONAL_DATA`, `CREATE_ACCOUNT`, `CREATE_LOAN_HISTORY`, `CREATE_SCHEDULE`, `DO_JOURNAL_ENTRY`, `DO_PLAN_CONTROL`, `FINALIZE_ADDTIONAL_PROCESS`, `GENERATE_ALLOCATED_PAYMENT_LIST`, `GET_ACC_TYPE_BY_STATUS`, `GET_AMOUNT_BY_RANGE`, `GET_FLOW_RATIO_INFO`, `GET_GL_ACC_FROM_MATRIX`, `GET_GL_VALUE`, `GET_INTEREST_CALC_DATES`, `GET_INTEREST_CALC_INFO`, `GET_STOP_RATIO_INFO`, `GET_TRN_CALLER_ID`, `G_DATE_TAB_TYPE`, `G_ENTRIES_LIST_REC`, `G_ENTRIES_LIST_TAB`, `G_LOAN_ACCOUNTS_REC_TYPE`, `G_LOAN_ACCOUNTS_TAB`, `LOAN_INT_DIFF_OPERATION`, `POST_INT_AMOUNT_TO_PLAN` | [ovd_amount_correction](api-reference.md#ovd-amount-correction); [create_tranche_history](api-reference.md#create-tranche-history); [do_create_tranche](api-reference.md#do-create-tranche); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation); [do_int_calculation](api-reference.md#do-int-calculation); [apex_krd2204_2_view](api-reference.md#apex-krd2204-2-view); [do_tranche_operation](api-reference.md#do-tranche-operation) via APEX_KRD2204_2_PIVOT_VIEW; [do_merge_tranche](api-reference.md#do-merge-tranche); [create_tranche](api-reference.md#create-tranche); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion); [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN; [do_tranche_operation](api-reference.md#do-tranche-operation); [get_plan_error](api-reference.md#get-plan-error) |
| `LOAN_REPORT_API` | `GET_LOAN_MESSAGE`, `GET_SCHEDULE_INFO` | [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range); [do_int_calculation](api-reference.md#do-int-calculation); [do_tranche_operation](api-reference.md#do-tranche-operation) via UPDATE_PAYMENT_PLAN |
| `RUHA3H` | `LOG` | [ovd_amount_correction](api-reference.md#ovd-amount-correction) |
| `TRN_BROKER` | `GET_ID`, `REGISTER_EOD` | [ovd_amount_correction](api-reference.md#ovd-amount-correction); [do_create_tranche](api-reference.md#do-create-tranche); [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation); [do_int_calculation](api-reference.md#do-int-calculation); [do_merge_tranche](api-reference.md#do-merge-tranche); [do_payment_plan_creation](api-reference.md#do-payment-plan-creation); [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) |

## Shared services and internal orchestration

| Public entry point | Internal / shared processing |
|---|---|
| [do_create_tranche](api-reference.md#do-create-tranche) | KRD2204 staging, VALIDATE and execution; [range amount](../loan-api/api-reference.md#get-amount-by-range) |
| [create_tranche](api-reference.md#create-tranche) | [get_loan_info](api-reference.md#get-loan-info), [calculate_date](api-reference.md#calculate-date), snapshot/history and [schedule generator](../loan-api/api-reference.md#create-schedule) |
| [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) | [Loan-level allocator](../loan-api/api-reference.md#generate-allocated-payment-list), [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) |
| [do_tranche_operation](api-reference.md#do-tranche-operation) | Private GET_LOAN_SCHE_INFO, UPDATE_PAYMENT_PLAN and APEX_KRD2204_2_PIVOT_VIEW; KRD2204 schedule delegates |
| [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) | Private PREPARE_LOANS_FOR_OVD_TRS, [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type), [ovd_amount_correction](api-reference.md#ovd-amount-correction), loan journals and history |
| [do_int_calculation](api-reference.md#do-int-calculation) | Private PEN_MAIN_CORRECTION, [interest date windows](../loan-api/api-reference.md#get-interest-calc-dates), [residual accounting](../loan-api/api-reference.md#loan-int-diff-operation), journals/history |
| [do_delete_operation](api-reference.md#do-delete-operation) | [table_log_operation](api-reference.md#table-log-operation), [create_tranche_history](api-reference.md#create-tranche-history), [delete_tranche](api-reference.md#delete-tranche) |
| [do_plan_control](api-reference.md#do-plan-control) | [get_plan_error](api-reference.md#get-plan-error); no local exemption-table lookup |

Unqualified utilities (R, M#, IN_LIST, ITE, M_TATIL_BUL, V, etc.) and schema collection/record types require ownership and contract review. Configured RESULT_FUNCTION is dynamic PL/SQL; its behavior is not fully resolved by this scan. Database objects are listed in [Data Model](data-model.md).

## Target Oracle verification

```sql
SELECT referenced_owner, referenced_name, referenced_type
FROM all_dependencies
WHERE owner = :schema_name
  AND name = 'LOAN_TRANCHE_API'
  AND type = 'PACKAGE BODY'
ORDER BY referenced_owner, referenced_type, referenced_name;
```

Check ALL_OBJECTS for validity and confirm shared types, grants and dynamic dependencies. No target database connection was available.

[← Back to Overview](README.md)
