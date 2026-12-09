# LOAN_API — Data Model & Database Access Register

[← Back to Overview](README.md)

## Coverage and interpretation

All 91 public declarations (47 procedures, 44 functions, overloads separately) were matched to their supplied Body sections. Eight named top-level private helpers were also scanned and associated with their public entry points. This is a source-derived lexical object register, **not a database schema or a complete SQL parser**.

| Measure | Result |
|---|---:|
| Public bodies scanned | 91 |
| Top-level private helpers scanned | 8 |
| Named object candidates with active references | 80 |

R = explicit SELECT-style FROM/JOIN (including detected comma joins); I = INSERT; U = UPDATE; D = DELETE; M = MERGE; Ref = named reference without a recognized direct SQL verb (including declarations, comma joins not detected or types). Codes are per method and reflect static occurrences, not guaranteed execution. GAIA-qualified and unqualified names are grouped by base name; IBS.ONLINE_CRD_BLOCK is retained qualified. Comments and string literals are excluded. Nested helpers are included with their containing method; SQL in strings, dynamic mapping, delegated packages, triggers, synonyms and dependencies of views require separate review. No physical constraints or object types are inferred.

## Object-to-method register

| Named object | Role / review context | Observed method references and access |
|---|---|---|
| `CARDS_ALL` | Card/loan linkage | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (R); [create_overdrafts](api-reference.md#create-overdrafts) (R/U) |
| `CREATE_SCHEDULE_PARAMETRS` | Autonomous request/error log | [get_created_schedule](api-reference.md#get-created-schedule) (R); [create_schedule](api-reference.md#create-schedule) (I/U); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (Ref) |
| `CS_ACCOUNT` | Account identity, balances and status | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (R); [get_loan_amount](api-reference.md#get-loan-amount) (R); [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) (R); [get_plan_error](api-reference.md#get-plan-error) (R); [get_new_acc](api-reference.md#get-new-acc) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_ovd_date_old](api-reference.md#get-ovd-date-old) (R); [get_account_feature](api-reference.md#get-account-feature) (R); [do_loan_control (1)](api-reference.md#do-loan-control-1) (R); [create_loan_history](api-reference.md#create-loan-history) (R); [update_loan_history](api-reference.md#update-loan-history) (R); [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) (R); [add_payment_details](api-reference.md#add-payment-details) (R); [do_Auto_Payment](api-reference.md#do-auto-payment) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [do_commission_recognition](api-reference.md#do-commission-recognition) (R); [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close) (R); [do_journal_control](api-reference.md#do-journal-control) (R); [do_com_schedule_allignment](api-reference.md#do-com-schedule-allignment) (R); [do_Loan_Delay_Int_Rate_Upd](api-reference.md#do-loan-delay-int-rate-upd) (R/U); [change_account_status](api-reference.md#change-account-status) (R); [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (R); [create_overdrafts](api-reference.md#create-overdrafts) (R/U); [get_new_ov_cont_no](api-reference.md#get-new-ov-cont-no) (R) |
| `DUAL` | Oracle one-row SQL source | [get_plan_error](api-reference.md#get-plan-error) (R); [get_standart_schedule](api-reference.md#get-standart-schedule) (R); [get_annuity_schedule](api-reference.md#get-annuity-schedule) (R) |
| `ENTRIES_LIST_TAB` | Journal staging | [do_journal_entry](api-reference.md#do-journal-entry) (R/I/D) |
| `EOD_PROGRAMS_EXCEPTION` | Source-observed object — see linked API logic | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [do_Auto_Payment](api-reference.md#do-auto-payment) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [create_overdrafts](api-reference.md#create-overdrafts) (R) |
| `GLBL_TRANSACTION` | Transaction identity and state | [do_delete_operation](api-reference.md#do-delete-operation) (U); [create_loan_history](api-reference.md#create-loan-history) (R); [do_int_calculation](api-reference.md#do-int-calculation) (Ref); [do_commission_recognition](api-reference.md#do-commission-recognition) (Ref); [do_create_tranche](api-reference.md#do-create-tranche) (R) |
| `GL_ACCOUNT_DEFINE` | Source-observed object — see linked API logic | [get_gl_acc_active_passive](api-reference.md#get-gl-acc-active-passive) (R); [create_account](api-reference.md#create-account) (Ref) |
| `GL_JOURNAL_LINES` | Posted accounting lines | [do_delete_operation](api-reference.md#do-delete-operation) (R); [create_loan_history](api-reference.md#create-loan-history) (R); [update_loan_history](api-reference.md#update-loan-history) (R) |
| `GL_SEGMENT_DEFINE` | Source-observed object — see linked API logic | [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `GL_SEGMENT_DEFINE_VWN` | Source-observed object — see linked API logic | [do_commission_recognition](api-reference.md#do-commission-recognition) (R) |
| `GL_URUN_HESAP_PR` | Configuration / reference data — see method | [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) (R); [create_account](api-reference.md#create-account) (Ref) |
| `IBS.ONLINE_CRD_BLOCK` | Online credit block and schedule update marker | [get_plan_error](api-reference.md#get-plan-error) (Ref); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (R/U) |
| `KRD_FON_VERILME` | Source-observed object — see linked API logic | [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) (U) |
| `KRD_GUARANTEE_C1` | Source-observed object — see linked API logic | [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) (R) |
| `KRD_GUARANTEE_MAIN` | Source-observed object — see linked API logic | [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) (R) |
| `KRD_GUARANTEE_RELATIONS` | Source-observed object — see linked API logic | [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) (R) |
| `KRD_KOM_EOD` | Commission recognition staging | [do_commission_recognition](api-reference.md#do-commission-recognition) (R/I/U) |
| `KRD_KOM_PLAN_DETAY` | Commission schedule | [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [do_commission_recognition](api-reference.md#do-commission-recognition) (R); [do_com_schedule_allignment](api-reference.md#do-com-schedule-allignment) (R/U) |
| `KRD_KOM_PLAN_DETAY_LOG` | Snapshot or temporary/log object — see method | [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `KRD_ODEME_PLAN` | Source-observed object — see linked API logic | [do_int_calculation](api-reference.md#do-int-calculation) via PREPARE_LOANS_FOR_INT_CALC (R); [get_plan_error](api-reference.md#get-plan-error) (R); [init_global_variables](api-reference.md#init-global-variables) (R) |
| `KRD_PYM_ORDER` | Source-observed object — see linked API logic | [get_loan_amount](api-reference.md#get-loan-amount) (R); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) (R); [add_payment_details](api-reference.md#add-payment-details) (R) |
| `KRD_SCOR_AUTO_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_EMANET_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_ESYA_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_MAIN` | Source-observed object — see linked API logic | [is_online_offer](api-reference.md#is-online-offer) (R) |
| `KRD_SCOR_ODEME_PLAN` | Source-observed object — see linked API logic | [get_schedule_from_memo](api-reference.md#get-schedule-from-memo) (R) |
| `KRD_SCOR_QARANT_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_REAL_ESTATE_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_SEHMLER_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_TEMINAT_ALAKA_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SCOR_ZAMIN_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_SKOR_GIROV_OTHER_C` | Source-observed object — see linked API logic | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R/U) |
| `KRD_TEKLIF` | Offer header | [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (Ref); [init_global_variables](api-reference.md#init-global-variables) (R) |
| `KRD_TEKLIF_DETAY` | Contract terms and state | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) (R); [do_int_calculation](api-reference.md#do-int-calculation) via PREPARE_LOANS_FOR_INT_CALC (R); [reverse_update](api-reference.md#reverse-update) (R); [get_loan_amount](api-reference.md#get-loan-amount) (R); [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) (R); [Get_Delay_Int_Rate](api-reference.md#get-delay-int-rate) (R); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) (R); [get_plan_error](api-reference.md#get-plan-error) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_ovd_date_old](api-reference.md#get-ovd-date-old) (R); [create_account](api-reference.md#create-account) (R/U); [do_loan_control (1)](api-reference.md#do-loan-control-1) (R); [do_loan_control (2)](api-reference.md#do-loan-control-2) (R); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) (R); [add_payment_details](api-reference.md#add-payment-details) (R); [do_Auto_Payment](api-reference.md#do-auto-payment) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R/U); [do_int_calculation](api-reference.md#do-int-calculation) (R); [do_guarantee_out](api-reference.md#do-guarantee-out) (R); [do_commission_recognition](api-reference.md#do-commission-recognition) (R); [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) (U); [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close) (R); [do_create_tranche](api-reference.md#do-create-tranche) (R); [change_account_status](api-reference.md#change-account-status) (R); [get_stop_ratio_info](api-reference.md#get-stop-ratio-info) (R); [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (Ref); [create_overdrafts](api-reference.md#create-overdrafts) (R/U); [get_new_ov_cont_no](api-reference.md#get-new-ov-cont-no) (R); [init_global_variables](api-reference.md#init-global-variables) (R); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (R/U) |
| `KRD_TEKLIF_NO` | Branch/month offer counter | [get_offer_id](api-reference.md#get-offer-id) (I/U) |
| `KRD_TEMINAT_TIP_PR` | Configuration / reference data — see method | [do_loan_collateral_out](api-reference.md#do-loan-collateral-out) (R) |
| `KRD_TESIS` | Facility and linked account references | [create_account](api-reference.md#create-account) (R/U); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) (R); [add_payment_details](api-reference.md#add-payment-details) (R); [do_Auto_Payment](api-reference.md#do-auto-payment) (R); [do_guarantee_out](api-reference.md#do-guarantee-out) (R); [do_commission_recognition](api-reference.md#do-commission-recognition) (R); [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close) (R); [do_com_schedule_allignment](api-reference.md#do-com-schedule-allignment) (R); [do_Loan_Delay_Int_Rate_Upd](api-reference.md#do-loan-delay-int-rate-upd) (R); [init_global_variables](api-reference.md#init-global-variables) (R); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (U) |
| `LOAN_ACCOUNTS` | Source-observed object — see linked API logic | [create_account](api-reference.md#create-account) (R) |
| `LOAN_ACC_TYPES_PR` | Configuration / reference data — see method | [post_int_amount_to_plan](api-reference.md#post-int-amount-to-plan) (R); [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) (R); [do_int_calculation](api-reference.md#do-int-calculation) via PREPARE_LOANS_FOR_INT_CALC (R); [get_loan_amount](api-reference.md#get-loan-amount) (R); [get_next_Plan_Pym](api-reference.md#get-next-plan-pym) (R); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) (R); [get_amount_for_pen_calc (2)](api-reference.md#get-amount-for-pen-calc-2) (R); [get_plan_error](api-reference.md#get-plan-error) (R); [get_new_acc](api-reference.md#get-new-acc) (R); [get_Annuity_Amount](api-reference.md#get-annuity-amount) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_ovd_date_old](api-reference.md#get-ovd-date-old) (R); [create_account](api-reference.md#create-account) (R); [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [do_non_cash_loan_close](api-reference.md#do-non-cash-loan-close) (R); [do_schedule_allignment](api-reference.md#do-schedule-allignment) (R) |
| `LOAN_ACC_TYPE_MAPPING` | Configuration / reference data — see method | [get_plan_error](api-reference.md#get-plan-error) (R); [get_acc_type_by_status](api-reference.md#get-acc-type-by-status) (R) |
| `LOAN_AMOUNT_RANGE_INFO` | Source-observed object — see linked API logic | [get_amount_by_range](api-reference.md#get-amount-by-range) (R) |
| `LOAN_CATEGORY` | Source-observed object — see linked API logic | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (R); [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `LOAN_CATEGORY_TEMP` | Snapshot or temporary/log object — see method | [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `LOAN_EOD_AUTO_CLOSE` | Auto-close tracking | [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) (R/I) |
| `LOAN_EOD_CONTROL` | Persisted plan-control diagnostics | [do_loan_control (1)](api-reference.md#do-loan-control-1) (R/D); [do_loan_control (2)](api-reference.md#do-loan-control-2) (I) |
| `LOAN_EOD_CONTROL_EXP` | Control exemptions | [do_plan_control](api-reference.md#do-plan-control) (R); [do_loan_control (2)](api-reference.md#do-loan-control-2) (R) |
| `LOAN_FLOW_RATIO_INFO` | Source-observed object — see linked API logic | [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_flow_ratio_info](api-reference.md#get-flow-ratio-info) (R) |
| `LOAN_FLOW_RATIO_INFO_LOG` | Snapshot or temporary/log object — see method | [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `LOAN_GLOBAL_PARAMETERS_PR` | Configuration / reference data — see method | [get_gl_value](api-reference.md#get-gl-value) (R) |
| `LOAN_HISTORY_MAPPING` | Configuration / reference data — see method | [add_column_update (1)](api-reference.md#add-column-update-1) (R) |
| `LOAN_INT_CALCULATION_DIFF_HISTORY` | Interest residual and correction history | [loan_int_diff_operation](api-reference.md#loan-int-diff-operation) (R/I/U/D) |
| `LOAN_INT_CALC_PARAMETERS` | Source-observed object — see linked API logic | [get_plan_error](api-reference.md#get-plan-error) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `LOAN_INT_CALC_STOP_FOR_GRACE` | Grace accrual exclusion staging | [do_int_calculation](api-reference.md#do-int-calculation) via PREPARE_LOANS_FOR_INT_CALC (R/I/D); [do_int_calculation](api-reference.md#do-int-calculation) (R) |
| `LOAN_INT_CALC_TYPES_PR` | Configuration / reference data — see method | [get_interest_calc_info](api-reference.md#get-interest-calc-info) (R); [get_basis_year_days_cnt](api-reference.md#get-basis-year-days-cnt) (R) |
| `LOAN_OPERATION_DESC` | Configuration / reference data — see method | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (Ref); [get_trn_caller_id](api-reference.md#get-trn-caller-id) (R); [create_journal_entries](api-reference.md#create-journal-entries) (R); [create_loan_history](api-reference.md#create-loan-history) (R); [update_loan_history](api-reference.md#update-loan-history) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (Ref); [do_int_calculation](api-reference.md#do-int-calculation) (Ref) |
| `LOAN_OPERATION_HISTORY` | Operation movements, modes and JSON | [evaluate_limit_amount](api-reference.md#evaluate-limit-amount) (R); [get_additional_info](api-reference.md#get-additional-info) (R); [reverse_update](api-reference.md#reverse-update) (R); [do_delete_operation](api-reference.md#do-delete-operation) (R); [do_loan_control (2)](api-reference.md#do-loan-control-2) (R); [create_loan_history](api-reference.md#create-loan-history) (R/I/U); [update_loan_history](api-reference.md#update-loan-history) (R/M) |
| `LOAN_OPERATION_VOUCHER` | Source-observed object — see linked API logic | [get_voucher_data_from_query](api-reference.md#get-voucher-data-from-query) (Ref); [create_journal_entries](api-reference.md#create-journal-entries) (R) |
| `LOAN_OVERDUE_MAPPING` | Configuration / reference data — see method | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R) |
| `LOAN_OVERDUE_TRANSIT_QUEUE` | Overdue/transit preparation queue | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R/I/D); [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) (Ref); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R) |
| `LOAN_PAYMENT_PLAN` | Standard scheduled obligations and settlement | [post_int_amount_to_plan](api-reference.md#post-int-amount-to-plan) (R/U); [get_amount_for_pen_calc (1)](api-reference.md#get-amount-for-pen-calc-1) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) (R); [do_int_calculation](api-reference.md#do-int-calculation) via PREPARE_LOANS_FOR_INT_CALC (R); [get_grace_info](api-reference.md#get-grace-info) (R); [get_next_Plan_Pym](api-reference.md#get-next-plan-pym) (R); [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) (R); [get_amount_for_pen_calc (2)](api-reference.md#get-amount-for-pen-calc-2) (R); [get_plan_error](api-reference.md#get-plan-error) (R); [get_Annuity_Amount](api-reference.md#get-annuity-amount) (R); [get_Pym_Startdate](api-reference.md#get-pym-startdate) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_ovd_date_old](api-reference.md#get-ovd-date-old) (R); [is_Payment_Date](api-reference.md#is-payment-date) (R); [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [recalculate_int_payment_plan](api-reference.md#recalculate-int-payment-plan) (R/U); [do_Auto_Payment](api-reference.md#do-auto-payment) (R); [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) (R/I/U); [do_int_calculation](api-reference.md#do-int-calculation) (R); [do_schedule_allignment](api-reference.md#do-schedule-allignment) (R/U); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (I/D) |
| `LOAN_PAYMENT_PLAN_LOG` | Snapshot or temporary/log object — see method | [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `LOAN_PORTFOLIO_LITE` | Source-observed object — see linked API logic | [do_loan_status_control](api-reference.md#do-loan-status-control) (R); [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) (R) |
| `LOAN_SCHEDULE_TYPES` | Configuration / reference data — see method | [get_plan_error](api-reference.md#get-plan-error) (R); [create_schedule](api-reference.md#create-schedule) (R) |
| `LOAN_SPECIAL_DAYS_PR` | Configuration / reference data — see method | [get_amount_for_pen_calc (2)](api-reference.md#get-amount-for-pen-calc-2) (R) |
| `LOAN_STOP_RATIO_INFO` | Source-observed object — see linked API logic | [table_log_operation](api-reference.md#table-log-operation) (R/I/D); [do_int_calculation](api-reference.md#do-int-calculation) (R); [get_stop_ratio_info](api-reference.md#get-stop-ratio-info) (R) |
| `LOAN_STOP_RATIO_INFO_LOG` | Snapshot or temporary/log object — see method | [table_log_operation](api-reference.md#table-log-operation) (R/I/D) |
| `LOAN_TEMPORARY_PAYMENT_PLAN` | Replacement-plan staging | [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (R/I/D) |
| `LOAN_TRANCHE_INFO` | Source-observed object — see linked API logic | [add_column_update (1)](api-reference.md#add-column-update-1) (R) |
| `LOAN_TRANCHE_LIMIT_CHANGES_HISTORY` | Source-observed object — see linked API logic | [do_Loan_Close_With_Collateral_Out](api-reference.md#do-loan-close-with-collateral-out) (R) |
| `LOAN_TRANCHE_PAYMENT_PLAN` | Tranche installments | [post_int_amount_to_plan](api-reference.md#post-int-amount-to-plan) (R/U) |
| `ODEME_PLAN_TMP` | Generated repayment rows | [create_schedule](api-reference.md#create-schedule) (I/U/D); [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (R); [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) (R/D) |
| `ODEME_PLAN_TMP2` | Special schedule workspace | [get_special_schedule](api-reference.md#get-special-schedule) (R/U) |
| `PKRD_TURKOD_PR` | Configuration / reference data — see method | [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) via PREPARE_LOANS_FOR_OVD_TRS (R); [get_overdue_min_amount](api-reference.md#get-overdue-min-amount) (R); [get_overdue_grace_days](api-reference.md#get-overdue-grace-days) (R); [get_ovd_date](api-reference.md#get-ovd-date) (R); [get_ovd_date_old](api-reference.md#get-ovd-date-old) (R); [do_int_calculation](api-reference.md#do-int-calculation) (R); [create_schedule](api-reference.md#create-schedule) (R); [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (R) |
| `SP_FAIZ_GUN_TANIM_PR` | Configuration / reference data — see method | [create_account](api-reference.md#create-account) (R) |
| `SP_URUN_PR` | Configuration / reference data — see method | [get_gl_acc_from_matrix](api-reference.md#get-gl-acc-from-matrix) (R) |
| `SS_KRD2201_0_LOG` | Snapshot or temporary/log object — see method | [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (Ref) |
| `SS_KRD2201_3_LOG` | Snapshot or temporary/log object — see method | [create_overdrafts](api-reference.md#create-overdrafts) via CREATE_OVERDRAFT_LOANS (Ref) |
| `SS_MUH1201_0_LOG` | Snapshot or temporary/log object — see method | [do_journal_entry](api-reference.md#do-journal-entry) (R); [create_journal_entries](api-reference.md#create-journal-entries) (R) |
| `TEMP_CARD_BALANCE` | Card balance comparison staging | [create_overdrafts](api-reference.md#create-overdrafts) (I) |

## Logical data relationships

```mermaid
flowchart LR
  L["KRD_TEKLIF_DETAY"] -->|"SENED_NO / DOC_NO"| P["LOAN_PAYMENT_PLAN"]
  L -->|"SENED_NO"| F["KRD_TESIS"]
  L -->|"SENED_NO / LOAN_DOC_NO"| A["CS_ACCOUNT"]
  L -->|"TEKLIF_ID"| O["KRD_TEKLIF"]
  T["GLBL_TRANSACTION"] -->|"TX_FID"| H["LOAN_OPERATION_HISTORY"]
  J["GL_JOURNAL_LINES"] -->|"posted journal movements"| H
  P -->|"snapshot by transaction"| S["LOAN_PAYMENT_PLAN_LOG"]
  C["LOAN_ACC_TYPES_PR"] -->|"ACC_TYPE configuration"| P
```

These are source-observed joins/associations, not a physical ERD or a statement of cardinality.

## Mutation and restoration highlights

| Operation family | Important effect | Method |
|---|---|---|
| Offer number | Counter update/insert and autonomous commit | [get_offer_id](api-reference.md#get-offer-id) |
| Interest residual | Delete/insert/close/reopen residuals | [loan_int_diff_operation](api-reference.md#loan-int-diff-operation) |
| Journal creation | Clear and refill staging, delegate posting | [do_journal_entry](api-reference.md#do-journal-entry) |
| Snapshot | Five supported source/snapshot pairs, delete then insert on restore | [table_log_operation](api-reference.md#table-log-operation) |
| History | I/U insert, D marks deleted; separate MERGE refresh | [create_loan_history](api-reference.md#create-loan-history); [update_loan_history](api-reference.md#update-loan-history) |
| Schedule generation | Temporary rows and independently committed request/error log | [create_schedule](api-reference.md#create-schedule) |
| Online credit plan | Full plan replacement, maturity updates, external block marker | [UPDATE_PAYMENT_PLAN](api-reference.md#update-payment-plan) |
| Overdraft | Card linkage and original account migration, conditional per-record commits | [create_overdrafts](api-reference.md#create-overdrafts) |
| Rate update | Tracking-account debit interest rate | [do_Loan_Delay_Int_Rate_Upd](api-reference.md#do-loan-delay-int-rate-upd) |
| Dynamic mapped updates | Table/column targets resolved from LOAN_HISTORY_MAPPING and JSON | [finalize_addtional_process](api-reference.md#finalize-addtional-process); [reverse_update](api-reference.md#reverse-update) |

## Verification in target schema

Use ALL_OBJECTS, ALL_TAB_COLUMNS, ALL_CONSTRAINTS and ALL_CONS_COLUMNS to verify object types, keys and relationships. Use ALL_DEPENDENCIES and inspect dynamic SQL to determine delegated effects. Verify whether temporary objects are session- or transaction-scoped before exercising unfiltered DML.

```sql
SELECT owner, object_name, object_type, status
FROM all_objects
WHERE owner IN ('GAIA','IBS')
  AND object_name IN ('LOAN_PAYMENT_PLAN','LOAN_OPERATION_HISTORY',
                      'ODEME_PLAN_TMP','CREATE_SCHEDULE_PARAMETRS',
                      'ONLINE_CRD_BLOCK')
ORDER BY owner, object_name, object_type;
```

No target database metadata or runtime DML test was available during this documentation review.

[← Back to Overview](README.md)
