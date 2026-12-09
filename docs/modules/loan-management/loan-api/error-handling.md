# LOAN_API — Error Handling & Transaction Boundaries

[← Back to Overview](README.md)

The register below synchronizes all 91 public declarations with their API Reference error summaries, including overloads. It describes active source behavior, not a guarantee of Oracle error numbers, production error frequency or downstream transaction outcomes. R, M#, S# and other delegated helpers require verification in the target environment; absence of an explicit check does not imply an operation cannot fail.

## Plan diagnostic catalog

GET_PLAN_ERROR may return a diagnostic string rather than raise for collected conditions. It appends at most nine numbered details while retaining the total count. DO_PLAN_CONTROL checks exemptions before invoking it and calls R on a non-NULL result. The ROWID worker instead inserts the diagnostic and commits.

| Code | Condition / treatment |
|---|---|
| E-001 | Contract lookup failure — R |
| E-002 | Schedule header lookup failure — R |
| E-003 | Schedule type lookup failure — collect; use schedule flags Y |
| E-004 | Open schedule and account balance mismatch; principal mismatch disables interest projection |
| E-005 | Remaining principal discrepancy — disabled in active source |
| E-006 | Payable nonzero balance in wrong status account type |
| E-007 | Open plan row in wrong status account type |
| E-008 | Interest row lacks corresponding principal row; disable projection |
| E-009 | Applicable variable-rate scan fails to find terminal rate |
| E-010 | Due outstanding interest exceeds accumulated interest |
| E-011 | Future interest discrepancy above configured tolerance |
| E-012 | Expected principal account absent; disable projection |
| E-013 | Positive scheduled interest on grace row |

See [get_plan_error](api-reference.md#get-plan-error) for the complete calculations and control sequence.

## Transaction and failure isolation

| Entry point | Explicit transaction behavior | Operational implication |
|---|---|---|
| [get_offer_id](api-reference.md#get-offer-id) | Autonomous counter COMMIT | Allocation persists even if caller rolls back |
| [create_schedule](api-reference.md#create-schedule) | Autonomous log INSERT/error UPDATE commits; no main commit | Temporary schedule changes remain subject to caller transaction |
| [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) | Conditional COMMIT if caller FID and document both NULL | Verify calling mode |
| [do_int_calculation](api-reference.md#do-int-calculation) | Preparation COMMIT; per-loan COMMIT or ROLLBACK with batch error | Earlier successful processing survives later failure |
| [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) | Queue COMMIT; per-group COMMIT or ROLLBACK with batch error | Queue and prior groups survive failures |
| [do_Auto_Payment](api-reference.md#do-auto-payment) | Per-candidate COMMIT; ROLLBACK and log on exception | Partial batch success possible |
| [do_loan_control worker](api-reference.md#do-loan-control-2) | COMMIT after inserting each nonempty diagnostic | Also commits other pending changes in the same transaction |
| [create_overdrafts](api-reference.md#create-overdrafts) | Conditional per-record commits; no explicit rollback | Restoration may commit before plan validation |
| [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) | Per-selected-row COMMIT; no explicit rollback | Verify error helper and caller cleanup |
| [do_delete_operation](api-reference.md#do-delete-operation), [reverse_update](api-reference.md#reverse-update) | No explicit commit/rollback in wrappers | Reversal and history consistency depend on caller and delegates |
| [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) | No explicit main commit/rollback; delegated schedule log autonomous | Plan replacement, dates and block flags require atomicity validation |
| [do_journal_entry](api-reference.md#do-journal-entry) | Staging DML; delegate posting; set CLOSED/ERR based on returned code | ERR is not necessarily raised as a local exception |

Do not assume that wrapping a test in ROLLBACK will undo autonomous or internally committed changes. Use isolated, non-production fixtures for write-path tests.

## Failure interpretation

- A returned NULL or zero may be an intentional fallback or a masked lookup error: see [get_account_feature](api-reference.md#get-account-feature), [Get_Delay_Int_Rate](api-reference.md#get-delay-int-rate), and [get_plan_paid_month_count](api-reference.md#get-plan-paid-month-count).
- The SON selector behavior has been reviewed and acknowledged by the project reviewer; it is documented as existing behavior, not an unresolved defect.
- The active GET_INCORRECT_DAYS path emits 1–31; its count wrapper returns -1 for NULL. Neither is currently a calendar-invalid-day test.
- A returned or ignored error code from an external posting/account service is not proof of success.
- Unsupported mode checks using NOT IN may not reject NULL; consult each method's exact predicate.
- The journal-control error text in the supplied source is unreadable because of encoding. Its trigger is documented without reconstructing the message.

## Public method error register

| Public declaration | Source-derived error / limitation summary |
|---|---|
| [do_delete_operation](api-reference.md#do-delete-operation) | Missing or ineligible history and excluded COURT_DECISION operations invoke R; dependent failures may propagate. |
| [do_plan_control](api-reference.md#do-plan-control) | Non-NULL plan diagnostic invokes R; delegated or assignment errors may propagate. |
| [do_loan_control (1)](api-reference.md#do-loan-control-1) | Nonempty control result table or inconsistent OV MAIN-account closure invokes R; utility and SQL errors may propagate. |
| [do_loan_control (2)](api-reference.md#do-loan-control-2) | No explicit local R call for returned diagnostics; query, validation and INSERT/COMMIT failures may propagate. |
| [do_loan_status_control](api-reference.md#do-loan-status-control) | Status/balance violations invoke R using configured message keys; per-row handler adds loan identity and SQLERRM. |
| [init_global_variables](api-reference.md#init-global-variables) | Missing document or invalid lookup is routed through application helpers; outer handler clears all cached records and raises FINALIZE. |
| [get_amount_by_range](api-reference.md#get-amount-by-range) | [Verified business/error conditions](error-handling.md). |
| [get_loan_amount](api-reference.md#get-loan-amount) | Unsupported non-NULL amount mode or missing configuration for an included nonzero row invokes R. |
| [get_offer_id](api-reference.md#get-offer-id) | No explicit application error handler; counter DML and formatting errors may propagate. |
| [create_account](api-reference.md#create-account) | Contract/facility/period lookup, condition failure, missing matrix account and account-creation exceptions invoke R. |
| [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) | Per-collateral exceptions invoke R with document and collateral context; nonzero posting return marks ERR without an explicit stop in this wrapper. |
| [do_guarantee_out](api-reference.md#do-guarantee-out) | Per-facility exceptions invoke R with account identity and SQLERRM. |
| [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) | Limit and per-loan exceptions invoke R; no explicit rollback. |
| [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close) | Per-facility exceptions invoke R with branch/customer/account and SQLERRM. |
| [change_account_status](api-reference.md#change-account-status) | Contract lookup errors and invalid action inside a nonempty account loop invoke R; dependent exceptions propagate. |
| [get_gl_acc_active_passive](api-reference.md#get-gl-acc-active-passive) | Missing, duplicate or failed account lookup invokes R. |
| [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) | Invalid base/account type, missing or ambiguous dimension/matrix rows and other lookup failures invoke R with context. |
| [get_account_feature](api-reference.md#get-account-feature) | All lookup exceptions are suppressed and return NULL. |
| [get_new_acc](api-reference.md#get-new-acc) | Incompatible/missing account type, existing same-type account and service failures invoke R. |
| [get_acc_type_by_status](api-reference.md#get-acc-type-by-status) | Missing mapping or other lookup failure invokes R; no fallback account type is returned explicitly. |
| [post_int_amount_to_plan](api-reference.md#post-int-amount-to-plan) | [Verified business/error conditions](error-handling.md). |
| [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) | Missing required configuration or payment-account coordinates, negative request or per-record payment greater than balance invokes R; no final full-allocation check. |
| [add_payment_details](api-reference.md#add-payment-details) | Account lookup failure, missing allocation type, nonpositive/excessive payment or incomplete payment-account coordinates invokes R. |
| [do_Auto_Payment](api-reference.md#do-auto-payment) | Invalid payment-type branch invokes R; candidate exceptions trigger rollback and batch-error logging. Outer utility and cursor errors may propagate. |
| [get_overdue_min_amount](api-reference.md#get-overdue-min-amount) | Missing product or other lookup failures invoke R. |
| [get_overdue_grace_days](api-reference.md#get-overdue-grace-days) | Missing product or other lookup failures invoke R. |
| [get_next_Plan_Pym](api-reference.md#get-next-plan-pym) | No explicit business exception; SQL errors may propagate. |
| [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) | No local exception handler; loan lookup or tranche/SQL errors may propagate. |
| [recalculate_int_payment_plan](api-reference.md#recalculate-int-payment-plan) | Unsupported non-NULL mode invokes R; SQL and calculation errors propagate. |
| [do_schedule_allignment](api-reference.md#do-schedule-allignment) | Negative payment amount invokes R; SQL errors propagate. |
| [do_com_schedule_allignment](api-reference.md#do-com-schedule-allignment) | Missing facility/account group invokes GLOG.ASSERT#; other SQL errors propagate. Unsupported option codes do not explicitly raise an error. |
| [get_special_schedule](api-reference.md#get-special-schedule) | No explicit public business error; initial annuity calculation has a catch-all fallback, other calculation and DML failures propagate. |
| [get_created_schedule](api-reference.md#get-created-schedule) | Missing saved record invokes R; other lookup, JSON and delegated errors propagate. |
| [create_schedule](api-reference.md#create-schedule) | Explicit date, convention, schedule configuration, rate-boundary and periodicity errors invoke R. Outer handler logs error/backtrace autonomously and re-raises. |
| [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) | Contract lookup, tranche rejection, schedule generation, mapping, DML or validation failures reach the outer R handler with backtrace; no explicit rollback. |
| [get_formatted_grace_from_list](api-reference.md#get-formatted-grace-from-list) | Invalid formatted result invokes R; parsing and conversion failures can propagate. |
| [get_grace_info](api-reference.md#get-grace-info) | Unsupported non-NULL mode invokes R; lookup/formatting exceptions can propagate. |
| [get_commission_schedule](api-reference.md#get-commission-schedule) | Missing dates, invalid date order and nonpositive commission invoke R; dependent calculation exceptions may propagate. |
| [add_months_for_loan](api-reference.md#add-months-for-loan) | No explicit application validation; invalid preferred-day inputs can cause nontermination or date arithmetic errors. |
| [get_Plan_Month_Count](api-reference.md#get-plan-month-count) | No explicit business error; dependent date computation failures can propagate. |
| [get_plan_paid_month_count](api-reference.md#get-plan-paid-month-count) | Invokes R with the literal message Salaaaam before the constant return; no local handler. |
| [get_plan_error](api-reference.md#get-plan-error) | E-001/E-002 invoke R; E-003 through E-013 are collected under the conditions above (E-005 disabled); other failures may propagate. |
| [get_Annuity_Amount](api-reference.md#get-annuity-amount) | No explicit application error; unsupported mode gives no matching date, and SQL errors may propagate. |
| [get_Pym_Startdate](api-reference.md#get-pym-startdate) | Missing base date or reconstructed date earlier than calendar reference invokes R; reconstruction exceptions fall back to month-end. |
| [is_Payment_Date](api-reference.md#is-payment-date) | No explicit business error; calendar or query exceptions may propagate. |
| [get_schedule_from_memo](api-reference.md#get-schedule-from-memo) | No explicit business validation; SQL and calculation exceptions propagate. |
| [get_standart_schedule](api-reference.md#get-standart-schedule) | No explicit public validation; collection access, conversion, date arithmetic and zero-denominator failures may propagate. |
| [get_annuity_schedule](api-reference.md#get-annuity-schedule) | Inner simulation exceptions invoke R with error backtrace; initial collection/seed initialization and dependent failures may propagate. |
| [get_interest_calc_info](api-reference.md#get-interest-calc-info) | [Verified business/error conditions](error-handling.md). |
| [loan_int_diff_operation](api-reference.md#loan-int-diff-operation) | Missing required inputs, invalid mode or negative amounts invoke R; configuration and DML errors may propagate. |
| [do_int_calculation](api-reference.md#do-int-calculation) | [Verified business/error conditions](error-handling.md). |
| [do_commission_recognition](api-reference.md#do-commission-recognition) | Non-month-end date, reconciliation mismatch or negative due amount invokes R. Posting error output is not explicitly checked. |
| [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) | [Verified business/error conditions](error-handling.md). |
| [get_interest_calc_dates](api-reference.md#get-interest-calc-dates) | [Verified business/error conditions](error-handling.md). |
| [get_interest_calc_dates_ex](api-reference.md#get-interest-calc-dates-ex) | [Verified business/error conditions](error-handling.md). |
| [get_basis_year_days_cnt](api-reference.md#get-basis-year-days-cnt) | Configuration lookup failures invoke R; numeric conversion errors can propagate. |
| [do_Loan_Delay_Int_Rate_Upd](api-reference.md#do-loan-delay-int-rate-upd) | A zero or NULL proposed rate with a nonzero current rate invokes R; per-account failures are reported with loan/account context. |
| [Get_Delay_Int_Rate](api-reference.md#get-delay-int-rate) | All caught exceptions return zero; unsupported selectors can return NULL without an exception. |
| [get_amount_for_pen_calc (2)](api-reference.md#get-amount-for-pen-calc-2) | Multiple special-period matches in initial check or invalid mode invoke R; other initial lookup errors are ignored. |
| [get_flow_ratio_info](api-reference.md#get-flow-ratio-info) | No explicit business error; query or collection errors propagate. |
| [get_stop_ratio_info](api-reference.md#get-stop-ratio-info) | No explicit business error; query or collection errors propagate. |
| [get_incorrect_days](api-reference.md#get-incorrect-days) | No explicit business error in the reachable path. |
| [get_incorrect_days_count](api-reference.md#get-incorrect-days-count) | No explicit business error; helper or SQL exceptions propagate. |
| [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) | Missing product invokes R; per-group failures rollback and log batch errors. Preparation and final utility errors are outside the per-group handler. |
| [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) | [Verified business/error conditions](error-handling.md). |
| [get_ovd_date](api-reference.md#get-ovd-date) | Unsupported non-NULL calculation mode invokes R; query and delegated errors may propagate. |
| [get_ovd_date_old](api-reference.md#get-ovd-date-old) | Invalid non-NULL calculation mode invokes R; lookup errors propagate. |
| [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) | [Verified business/error conditions](error-handling.md). |
| [do_create_tranche](api-reference.md#do-create-tranche) | Missing CREATE inputs, loan or transaction lookup failure, invalid operation and dependent-operation exceptions invoke R. |
| [create_overdrafts](api-reference.md#create-overdrafts) | Invalid non-NULL mode invokes R; per-candidate errors invoke R with context; private contract helper wraps errors as -20001. No explicit rollback. |
| [get_new_ov_cont_no](api-reference.md#get-new-ov-cont-no) | Missing account invokes R; other account lookup failures invoke R with a customer-data error. Count/formatting errors propagate. |
| [table_log_operation](api-reference.md#table-log-operation) | Missing document/FID, invalid non-NULL mode, invalid logging state or unsupported table invokes R; SQL failures propagate. |
| [do_journal_entry](api-reference.md#do-journal-entry) | Invalid non-NULL mode invokes R inside processing gate; posting error sets ERR; dependent exceptions propagate. |
| [create_journal_entries](api-reference.md#create-journal-entries) | Operation lookup failure, missing group template, column conversion or requirement evaluation errors invoke R; outer handler adds operation context. |
| [do_journal_control](api-reference.md#do-journal-control) | Matching loan-linked non-PYMT account invokes R; message encoding is unreadable in the supplied source. |
| [get_trn_caller_id](api-reference.md#get-trn-caller-id) | Missing operation mapping or another lookup failure invokes R. |
| [get_voucher_data_from_query](api-reference.md#get-voucher-data-from-query) | NULL query, invalid non-NULL result type, missing group code, empty result or multiple SINGLE_ROW records invoke R; SQL and conversion failures are caught by the cursor-cleanup handler. |
| [get_gl_value](api-reference.md#get-gl-value) | Missing, duplicate or otherwise failed parameter lookup invokes R. |
| [clear_addtional_data](api-reference.md#clear-addtional-data) | No explicit business validation; logging or JSON initialization errors may propagate. |
| [add_additional_group](api-reference.md#add-additional-group) | No explicit business validation; invalid JSON nesting or logging failures may propagate. |
| [end_additional_group](api-reference.md#end-additional-group) | No explicit business error; JSON nesting and logging errors may propagate. |
| [add_additional_info (1)](api-reference.md#add-additional-info-1) | Invalid workspace state invokes R; JSON or logging errors may propagate. |
| [add_additional_info (2)](api-reference.md#add-additional-info-2) | Inherits the delegated overload's state and serialization errors. |
| [add_column_update (1)](api-reference.md#add-column-update-1) | Invalid state, mapping lookup failure and UNKNOWN data type invoke R; tranche lookup and collection assignment errors can propagate. |
| [add_column_update (2)](api-reference.md#add-column-update-2) | Inherits mapping and state errors from the delegated overload. |
| [finalize_addtional_process](api-reference.md#finalize-addtional-process) | Invalid state, unsupported data type/table and failed UPDATE invoke R. No local rollback. |
| [reverse_update](api-reference.md#reverse-update) | History lookup failure invokes R; offer lookup falls back to X. JSON, mapping, restore and child-operation errors may propagate. |
| [create_loan_history](api-reference.md#create-loan-history) | Operation/transaction lookup failure, incomplete metadata state, invalid history mode and deletion-order violations invoke R; outer handler clears metadata workspace and reports SQLERRM. |
| [update_loan_history](api-reference.md#update-loan-history) | NULL FID, missing/duplicate history and operation-definition lookup failures invoke R; MERGE or dependent control failures can propagate. |
| [get_additional_info](api-reference.md#get-additional-info) | No local exception handler; lookup and JSON processing failures may propagate. |
| [is_online_offer](api-reference.md#is-online-offer) | No explicit business error; recursive or query errors may propagate. |

## Operational review checklist

Confirm package validity and helper error codes, check actual transaction states and batch diagnostics, reconcile plan/account balances, and verify required configuration before repeating a failed write operation. Never blindly rerun a partially committed batch. See [Workflows](workflows.md), [Data Model](data-model.md), and [Dependencies](dependencies.md).

[← Back to Overview](README.md)
