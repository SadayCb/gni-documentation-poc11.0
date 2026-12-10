# LOAN_CATEGORY_API — Dependencies & Integration Map

[← Back to Overview](README.md)

## Source scope

All 14 public bodies and the private helper were scanned. **14 selected qualified external components** are listed below. Members include calls, globals, types and, for IBS, schema objects. Package-level GLBL.GETSYSDATE initialization and dynamic execution are described separately. No claim of deployed ownership, grants, transitive coverage or runtime resolution is made.

| Component | Observed members | Entry points |
|---|---|---|
| `LOAN_API` | `CHANGE_ACCOUNT_STATUS`, `CLEAR_ADDTIONAL_DATA`, `CREATE_LOAN_HISTORY`, `CREATE_OVERDRAFTS`, `DO_JOURNAL_ENTRY`, `DO_PLAN_CONTROL`, `FINALIZE_ADDTIONAL_PROCESS`, `GET_GL_ACC_ACTIVE_PASSIVE`, `GET_GL_ACC_FROM_MATRIX`, `GET_PLAN_PAYMENT_AMOUNT`, `GET_TRN_CALLER_ID`, `G_ENTRIES_LIST_REC`, `G_ENTRIES_LIST_TAB`, `G_LOAN_ACCOUNTS_REC_TYPE`, `G_LOAN_ACCOUNTS_TAB`, `TABLE_LOG_OPERATION` | [apply_court_decision](api-reference.md#apply-court-decision); [collect_payment](api-reference.md#collect-payment); [do_close_operation](api-reference.md#do-close-operation); [do_close_loans_ex](api-reference.md#do-close-loans-ex); [change_ov_status](api-reference.md#change-ov-status); [fill_acc_tab](api-reference.md#fill-acc-tab) |
| `LOAN_TRANCHE_API` | `DO_TRANCHE_OPERATION`, `G_LOAN_TRANCHE_TAB` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `TRN_BROKER` | `GET_ID`, `REGISTER` | [apply_court_decision](api-reference.md#apply-court-decision); [set_charge_off_status](api-reference.md#set-charge-off-status); [do_close_operation](api-reference.md#do-close-operation); [do_close_loans_ex](api-reference.md#do-close-loans-ex) |
| `GLBL` | `GETSYSDATE` | [apply_court_decision](api-reference.md#apply-court-decision); [set_charge_off_status](api-reference.md#set-charge-off-status); [collect_payment](api-reference.md#collect-payment); [do_close_operation](api-reference.md#do-close-operation); [do_close_loans_ex](api-reference.md#do-close-loans-ex); [set_new_category](api-reference.md#set-new-category) |
| `GLBL_CCY` | `GET_CUR_RATE` | [apply_court_decision](api-reference.md#apply-court-decision); [collect_payment](api-reference.md#collect-payment) |
| `GLBL_FWK` | `GET_USER_NAME` | [apply_court_decision](api-reference.md#apply-court-decision); [set_charge_off_status](api-reference.md#set-charge-off-status); [set_new_category](api-reference.md#set-new-category) |
| `GLBL_HESAP` | `GET_ACCOUNT_PR` | [do_close_operation](api-reference.md#do-close-operation); [do_close_loans_ex](api-reference.md#do-close-loans-ex) |
| `GLBL_BAKIYE` | `ACCOUNT_BALANCE` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `GNI_UTILITY` | `DELETE_BATCH_ERROR` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `IBS` | `ACCOUNT`, `ACCOUNT_CATEGORY_TYPE`, `CREDIT_CONTRACT`, `CREDIT_SETTLEMENT_LINK`, `DEPOSIT_CONTRACT`, `GET_CRD_PERC_ACCOUNTING_SUM`, `OBJECT_ACCOUNT` | [apply_court_decision](api-reference.md#apply-court-decision); [is_payed](api-reference.md#is-payed); [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs); [has_payment](api-reference.md#has-payment) |
| `OAPI_CORE` | `GETGNIPRODUCTCODE` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `RESERVE_CALC_PKG` | `GET_RSV_ACCOUNT_BY_ACC_TYPE` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `KRD2204_0_API` | `G_CALLER`, `G_FID`, `G_TXFID`, `UPDATE_PAYMENT_PLAN` | [apply_court_decision](api-reference.md#apply-court-decision) |
| `APEX_KRD2204_0_COLL_P` | `G_NEW_FID` | [apply_court_decision](api-reference.md#apply-court-decision) |

## Shared service contracts

| Integration | Source-visible purpose |
|---|---|
| [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry) | Conditional POST from court, collection and closure |
| [LOAN_API.table_log_operation](../loan-api/api-reference.md#table-log-operation) | Category, interest-stop and standard-plan snapshots in court processing |
| [LOAN_API.create_loan_history](../loan-api/api-reference.md#create-loan-history) | Court and automatic limit closure history |
| [LOAN_API.finalize_addtional_process](../loan-api/api-reference.md#finalize-addtional-process) | Court additional metadata finalization |
| [LOAN_API.do_plan_control](../loan-api/api-reference.md#do-plan-control) | Court configuration-dependent control |
| [LOAN_TRANCHE_API.do_tranche_operation](../loan-tranche-api/api-reference.md#do-tranche-operation) | STOP_INT / ALLOCATE then COURT_DECISION / PAYMENT |
| [LOAN_API.create_overdrafts](../loan-api/api-reference.md#create-overdrafts) | Explicit CLOSE_LOAN for CHANGE_OV_STATUS and standard closure; default mode for extended closure |
| [LOAN_API.change_account_status](../loan-api/api-reference.md#change-account-status) | Account closure |
| KRD2204_0_API / APEX_KRD2204_0_COLL_P | Standard plan update and session-level FID/caller context |
| IBS / DWMAIN | Legacy aggregate service and remote history through DW2_USERS |
| RESERVE_CALC_PKG | Reserve/expense account lookup for active WOFF refund branches |

The cross-package links refer to the already documented shared interfaces, not a new audit of those package sources.

## Dynamic execution and shared state

- RUN_LOAN_CATEGORY dispatches stored PROC_NAME fragments; no explicit active-flag filter or ORDER BY.
- SET_CHARGE_OFF_STATUS inserts worklist candidates using PARAM_QUERY; DO_CLOSE_OPERATION embeds closure selection predicates and DO_CLOSE_LOANS_EX expects a complete configured query fragment. Their contracts are not interchangeable.
- Package initialization captures L_DATE through GLBL.GETSYSDATE and fixed L_MIG_DATE; APPLY_COURT_DECISION has its own mutable migration date. G_DOC_NO is declared without an initializer and no assignment is present in the supplied Body.
- Unqualified helpers R and P, types (including CREATE_SCHEDULE_PARAMETRS), database links and trigger effects need deployed metadata review.

## Oracle metadata verification

```sql
SELECT referenced_owner, referenced_name, referenced_type
FROM all_dependencies
WHERE owner = :schema_name
  AND name = 'LOAN_CATEGORY_API'
  AND type = 'PACKAGE BODY'
ORDER BY referenced_owner, referenced_name;
```

See [Data Model](data-model.md) for database access. No target database connection was available.

[← Back to Overview](README.md)
