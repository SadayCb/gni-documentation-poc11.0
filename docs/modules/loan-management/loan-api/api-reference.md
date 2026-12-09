# LOAN_API — API Reference

[← Back to Overview](README.md) · [Workflows](workflows.md) · [Data Model](data-model.md) · [Dependencies](dependencies.md) · [Error Handling](error-handling.md)

<a id="api-index"></a>
## API Index

### [Loan operations and controls](#domain-loan-operations-and-controls)

Coordinates loan operations, validation, and operational control checks.

**Procedures**
- [do_delete_operation](#do-delete-operation)
- [do_plan_control](#do-plan-control)
- [do_loan_control](#do-loan-control-1) — 2 parameters
- [do_loan_control](#do-loan-control-2) — 4 parameters
- [do_loan_status_control](#do-loan-status-control)
- [init_global_variables](#init-global-variables)

**Functions**
- [get_amount_by_range](#get-amount-by-range)
- [get_loan_amount](#get-loan-amount)
- [get_offer_id](#get-offer-id)

### [Accounts, guarantees and closure](#domain-accounts-guarantees-and-closure)

Manages loan-linked accounts, guarantees, collateral release, and closure activities.

**Procedures**
- [create_account](#create-account)
- [do_loan_collateral_out](#do-loan-collateral-out)
- [do_guarantee_out](#do-guarantee-out)
- [do_Loan_Close_With_Collateral_Out](#do-loan-close-with-collateral-out)
- [do_non_cash_loan_close](#do-non-cash-loan-close)
- [change_account_status](#change-account-status)

**Functions**
- [get_gl_acc_active_passive](#get-gl-acc-active-passive)
- [get_gl_acc_from_matrix](#get-gl-acc-from-matrix)
- [get_account_feature](#get-account-feature)
- [get_new_acc](#get-new-acc)
- [get_acc_type_by_status](#get-acc-type-by-status)

### [Payments and balances](#domain-payments-and-balances)

Allocates and evaluates loan payments, plan amounts, and outstanding amounts.

**Procedures**
- [post_int_amount_to_plan](#post-int-amount-to-plan)
- [generate_allocated_payment_list](#generate-allocated-payment-list)
- [add_payment_details](#add-payment-details)
- [do_Auto_Payment](#do-auto-payment)

**Functions**
- [get_overdue_min_amount](#get-overdue-min-amount)
- [get_overdue_grace_days](#get-overdue-grace-days)
- [get_next_Plan_Pym](#get-next-plan-pym)
- [get_plan_payment_amount](#get-plan-payment-amount)

### [Payment schedules and dates](#domain-payment-schedules-and-dates)

Produces and adjusts repayment schedules, installment dates, and grace-period information.

**Procedures**
- [recalculate_int_payment_plan](#recalculate-int-payment-plan)
- [do_schedule_allignment](#do-schedule-allignment)
- [do_com_schedule_allignment](#do-com-schedule-allignment)
- [get_special_schedule](#get-special-schedule)
- [get_created_schedule](#get-created-schedule)
- [create_schedule](#create-schedule)
- [UPDATE_PAYMENT_PLAN](#update-payment-plan)

**Functions**
- [get_formatted_grace_from_list](#get-formatted-grace-from-list)
- [get_grace_info](#get-grace-info)
- [get_commission_schedule](#get-commission-schedule)
- [add_months_for_loan](#add-months-for-loan)
- [get_Plan_Month_Count](#get-plan-month-count)
- [get_plan_paid_month_count](#get-plan-paid-month-count)
- [get_plan_error](#get-plan-error)
- [get_Annuity_Amount](#get-annuity-amount)
- [get_Pym_Startdate](#get-pym-startdate)
- [is_Payment_Date](#is-payment-date)
- [get_schedule_from_memo](#get-schedule-from-memo)
- [get_standart_schedule](#get-standart-schedule)
- [get_annuity_schedule](#get-annuity-schedule)

### [Interest, penalties and rates](#domain-interest-penalties-and-rates)

Calculates or retrieves interest, penalty bases, rates, and recognition information.

**Procedures**
- [get_interest_calc_info](#get-interest-calc-info)
- [loan_int_diff_operation](#loan-int-diff-operation)
- [do_int_calculation](#do-int-calculation)
- [do_commission_recognition](#do-commission-recognition)
- [do_Loan_Delay_Int_Rate_Upd](#do-loan-delay-int-rate-upd)

**Functions**
- [get_amount_for_pen_calc](#get-amount-for-pen-calc-1) — date, varchar2
- [get_interest_calc_dates](#get-interest-calc-dates)
- [get_interest_calc_dates_ex](#get-interest-calc-dates-ex)
- [get_basis_year_days_cnt](#get-basis-year-days-cnt)
- [Get_Delay_Int_Rate](#get-delay-int-rate)
- [get_amount_for_pen_calc](#get-amount-for-pen-calc-2) — Varchar2, Date
- [get_flow_ratio_info](#get-flow-ratio-info)
- [get_stop_ratio_info](#get-stop-ratio-info)
- [get_incorrect_days](#get-incorrect-days)
- [get_incorrect_days_count](#get-incorrect-days-count)

### [Delinquency and status](#domain-delinquency-and-status)

Determines overdue transitions, overdue dates, and related overdue processing.

**Procedures**
- [do_overdue_transit_operation](#do-overdue-transit-operation)

**Functions**
- [get_ovd_trs_oper_type](#get-ovd-trs-oper-type)
- [get_ovd_date](#get-ovd-date)
- [get_ovd_date_old](#get-ovd-date-old)

### [Limits, tranches and overdrafts](#domain-limits-tranches-and-overdrafts)

Evaluates credit limits, creates tranches, and processes overdraft contracts.

**Procedures**
- [evaluate_limit_amount](#evaluate-limit-amount)
- [do_create_tranche](#do-create-tranche)
- [create_overdrafts](#create-overdrafts)

**Functions**
- [get_new_ov_cont_no](#get-new-ov-cont-no)

### [Accounting and audit](#domain-accounting-and-audit)

Creates accounting postings and retrieves accounting mappings and journal information.

**Procedures**
- [table_log_operation](#table-log-operation)
- [do_journal_entry](#do-journal-entry)
- [create_journal_entries](#create-journal-entries)
- [do_journal_control](#do-journal-control)

**Functions**
- [get_trn_caller_id](#get-trn-caller-id)
- [get_voucher_data_from_query](#get-voucher-data-from-query)
- [get_gl_value](#get-gl-value)

### [History, metadata and reversal](#domain-history-metadata-and-reversal)

Captures transaction metadata and loan operation history, and supports reversal of recorded changes.

**Procedures**
- [clear_addtional_data](#clear-addtional-data)
- [add_additional_group](#add-additional-group)
- [end_additional_group](#end-additional-group)
- [add_additional_info](#add-additional-info-1) — varchar2, varchar2
- [add_additional_info](#add-additional-info-2) — varchar2, date
- [add_column_update](#add-column-update-1) — varchar2, varchar2
- [add_column_update](#add-column-update-2) — varchar2, date
- [finalize_addtional_process](#finalize-addtional-process)
- [reverse_update](#reverse-update)
- [create_loan_history](#create-loan-history)
- [update_loan_history](#update-loan-history)

**Functions**
- [get_additional_info](#get-additional-info)
- [is_online_offer](#is-online-offer)

<a id="domain-loan-operations-and-controls"></a>
## Loan operations and controls

**Responsibility:** Coordinates loan operations, validation, and operational control checks.

[↑ API Index](#api-index)

### Procedures

<a id="do-delete-operation"></a>
#### do_delete_operation

**Type:** Procedure

**Description**

Coordinates the reversal of an existing loan operation, including tranche restoration, mapped updates, accounting journal treatment, transaction-state changes and history maintenance. It works against the original transaction FID.

##### 1. History eligibility and date control

Read OPER_TYPE, DOC_NO, ADDITIONAL_INFO and TRN_DATE from LOAN_OPERATION_HISTORY, matching P_TX_FID. The history row must have TRN_TYPE different from D. With the default P_DATE_CONTROL = 'Y', its date must equal GLBL.GETSYSDATE. Passing exactly N bypasses the same-date filter. The SELECT INTO must return one row; any lookup exception invokes R.

COURT_DECISION is explicitly excluded from the reversal path and invokes a not-declared deletion error. Other non-NULL operation types enter the normal path; no exhaustive whitelist is present.

##### 2. Restore loan and tranche state

Call LOAN_TRANCHE_API.DO_DELETE_OPERATION(P_TX_FID), then LOAN_API.REVERSE_UPDATE(P_TX_FID). The latter restores previous mapped values and logged table state and may request deletion of related operations. This method therefore relies on retained history and the behavior of its delegates.

##### 3. Accounting treatment by original date

Count GL_JOURNAL_LINES records matching the transaction FID and JE_STATUS = 'P'. Only if at least one posted line exists does the method request accounting reversal:

| Original transaction date | Accounting call |
|---|---|
| Equals logical business date | MM_ACCOUNTING#.FIS_SIL(P_TX_FID, L_ERR) |
| Different from logical business date | KRD_EOD.TERS_FIS_KES with the transaction FID and a reversal description |
| No posted lines | Neither accounting call is executed |

The local L_ERR value populated by FIS_SIL is not subsequently checked in this body. The exact implementation and transaction effects of these accounting calls are outside the supplied package.

##### 4. Transaction state and history

Update GLBL_TRANSACTION for the transaction FID, setting TRN_ARG = 'D' and TRN_STATE = 'DELETED'. No explicit affected-row validation follows this update. Then call CREATE_LOAN_HISTORY with the original operation type, document, original transaction date, transaction FID and TRN_TYPE = 'D'. This is a history state transition through a delegated method, not a direct DELETE of the history row here.

##### 5. Optional plan control and transaction boundary

Call DO_PLAN_CONTROL for the original document only when P_PLAN_CONTROL is exactly Y and the operation type is not OVD_AMOUNT_CORRECTION. The default date of the delegated procedure is used.

There is no explicit COMMIT or ROLLBACK in DO_DELETE_OPERATION, and no outer exception handler after the initial lookup block. Failures during reversal can propagate after earlier changes have been made. Atomicity depends on the surrounding transaction and the called packages.

**Source reference:** supplied LOAN_API Body, lines 2109–2175; Specification, lines 166–168.

**Signature**

```sql
procedure do_delete_operation(p_tx_fid       number,
                                p_date_control varchar2 default 'Y',
                                p_plan_control varchar2 default 'Y');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Original transaction FID whose history and posted journals drive reversal |
| `p_date_control` | IN | N bypasses same-business-date requirement; otherwise the original date must match |
| `p_plan_control` | IN | Y enables post-reversal plan control except for OVD_AMOUNT_CORRECTION |

**Dependencies:** LOAN_TRANCHE_API, MM_ACCOUNTING#, KRD_EOD, GLBL; [reverse_update](#reverse-update), [create_loan_history](#create-loan-history), [do_plan_control](#do-plan-control).

**Errors:** Missing or ineligible history and excluded COURT_DECISION operations invoke R; dependent failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="do-plan-control"></a>
#### do_plan_control

**Type:** Procedure

**Description**

Acts as a single-loan validation gate. It delegates the detailed repayment-plan checks to GET_PLAN_ERROR and reports a nonempty diagnostic through the application's R error helper.

##### 1. Control exemption

Count LOAN_EOD_CONTROL_EXP rows whose DOC_NO equals P_DOCUMENT_NO. If at least one row exists, return immediately without calling GET_PLAN_ERROR. No date, operation type or validity-period predicate is applied to this exemption lookup. Multiple exemption records have the same effect as one.

##### 2. Evaluate the repayment plan

For a nonexempt document, call GET_PLAN_ERROR(P_DOCUMENT_NO, P_DATE). The returned diagnostic is assigned to a local VARCHAR2(4000) variable. If the diagnostic is non-NULL, pass the complete value to R. Otherwise the procedure returns normally.

The delegated function performs the account-balance, schedule and interest consistency checks described in [get_plan_error](#get-plan-error). Its own exclusions and tranche delegation remain applicable. The wrapper does not interpret individual diagnostic codes or automatically repair inconsistencies. A diagnostic exceeding the local variable's capacity can fail during assignment.

##### 3. Illustrative outcomes

| Exemption exists? | GET_PLAN_ERROR result | Wrapper action |
|---|---|---|
| Yes | Not evaluated | Return |
| No | NULL | Return |
| No | E-004 diagnostic, for example | Invoke R with the diagnostic |

A normal return means that this control path did not report an error; it does not establish that an exempt loan was validated.

##### 4. Transaction effects

No direct DML, COMMIT, ROLLBACK or local exception handler occurs. Errors from the delegated function, diagnostic assignment and R may propagate. The caller determines whether to roll back or otherwise handle a failed control.

**Source reference:** supplied LOAN_API Body, lines 5242–5259; Specification, lines 359–360.

**Signature**

```sql
procedure do_plan_control(p_document_no in varchar2,
                            p_date        date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_document_no` | IN | Loan document used for exemption lookup and plan validation |
| `p_date` | IN | Reference date forwarded unchanged to GET_PLAN_ERROR; defaults to logical business date |

**Dependencies:** LOAN_EOD_CONTROL_EXP; [get_plan_error](#get-plan-error). See [Dependency register](dependencies.md).

**Errors:** Non-NULL plan diagnostic invokes R; delegated or assignment errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="do-loan-control-1"></a>
#### do_loan_control

**Type:** Procedure

**Description**

Orchestrates a portfolio-level loan validation task, examines its persisted error results and additionally checks consistency between overdraft-account closure and loan-contract closure. This two-parameter overload is the coordinator rather than the ROWID-range worker.

##### 1. Initialize the control run

Obtain a transaction FID through TRN_BROKER.GET_ID during local initialization. The local FID is not subsequently referenced in this method. Delete all rows from LOAN_EOD_CONTROL without filtering by date, operation, document or FID. The result table is therefore cleared at the start of every coordinator invocation.

##### 2. Dispatch the configured task

Call GNI_UTILITY.RUN_TASK with the following arguments:

| Argument | Value |
|---|---|
| P_TASK_CODE | LOAN_CONTROL |
| P_TASK_TYPE | X |
| P_VALUE | P_OPER_TYPE |
| P_VALUE_D | P_DATE |

The worker overload [do_loan_control (ROWID range)](#do-loan-control-2) provides the matching bounded validation logic in this package. The exact utility configuration, worker dispatch, parallelism, wait behavior and transaction boundaries are not established by the supplied LOAN_API body.

##### 3. Evaluate collected diagnostics

Count all rows in LOAN_EOD_CONTROL after RUN_TASK returns. If the count is greater than zero, invoke R with a message identifying the requested operation and directing the operator to LOAN_EOD_CONTROL for details. The coordinator does not concatenate individual diagnostics, revalidate failed documents or correct payment plans.

Because the table is cleared and counted without run-specific predicates, overlapping runs require attention to the actual table/session isolation and task configuration. Their behavior cannot be established without the table definition and utility implementation.

##### 4. Additional overdraft closure control

The subsequent cursor joins KRD_TEKLIF_DETAY to CS_ACCOUNT by SENED_NO = LOAN_DOC_NO. A record is selected when ACC_TYPE = MAIN, KREDIT_KHAT = OV, ACC_CLOSED_DATE is non-NULL and the loan KDATE is NULL. For each match, invoke R with the document number and the inconsistent closure state.

This check has no operation, processing-date, product or exemption filter. It runs if execution reaches that point, including when the previous diagnostic count is zero.

Example: an OV contract with a closed MAIN account but a NULL contract KDATE meets the error condition even if the earlier plan-validation task reports no diagnostics.

##### 5. Transaction boundary

The coordinator has no explicit COMMIT, ROLLBACK or local exception handler. Its initial DELETE is direct DML; any further transaction effects belong to the task utility, error helper and caller. The method does not return a diagnostic collection or a transaction FID.

**Source reference:** supplied LOAN_API Body, lines 5261–5301; Specification, lines 362–363.

**Signature**

```sql
procedure do_loan_control(p_oper_type varchar2 default null,
                            p_date      date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Optional operation filter passed to the configured LOAN_CONTROL task |
| `p_date` | IN | Plan-validation reference date passed to the task as P_VALUE_D |

**Dependencies:** TRN_BROKER.GET_ID, GNI_UTILITY.RUN_TASK, LOAN_EOD_CONTROL, KRD_TEKLIF_DETAY, CS_ACCOUNT; [ROWID-range overload](#do-loan-control-2). See [Dependency register](dependencies.md).

**Errors:** Nonempty control result table or inconsistent OV MAIN-account closure invokes R; utility and SQL errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="do-loan-control-2"></a>
#### do_loan_control

**Type:** Procedure

**Description**

Performs loan-plan validation within an inclusive physical ROWID interval and persists nonempty diagnostics in LOAN_EOD_CONTROL. The two extra ROWID arguments distinguish this worker overload from the task coordinator.

##### 1. Establish processing context

Capture GLBL.GETSYSDATE in L_DATE during local initialization. If GLBL_FWK.GET_USER_NAME returns NULL, call GLBL.SETUN('EOD'). No explicit restoration of the prior user context appears in the method.

##### 2. Common candidate selection

Both cursor branches read KRD_TEKLIF_DETAY with these predicates:

- KDATE IS NULL.
- URUN_KOD NOT IN (50001).
- No matching DOC_NO in LOAN_EOD_CONTROL_EXP.
- ROWID BETWEEN P_MIN_ROWID AND P_MAX_ROWID, inclusive.

A NULL product code does not pass NOT IN; NULL range bounds do not act as unrestricted bounds. There is no ORDER BY, branch filter, or direct account-balance test. Both ROWID bounds are required by the public signature.

##### 3. Operation-specific scope

| P_OPER_TYPE | Additional eligibility |
|---|---|
| NULL | No operation-history requirement |
| Non-NULL | At least one LOAN_OPERATION_HISTORY row for the document with OPER_TYPE equal to the supplied code and TRN_DATE equal to L_DATE |

The history predicate uses the current logical business date captured in L_DATE, not P_DATE. It does not filter history TRN_TYPE, so deleted history rows are not explicitly excluded. P_DATE is used independently as the reference date passed to GET_PLAN_ERROR.

For example, if the logical business date is 9 December and P_DATE is 8 December, operation-specific selection searches history dated 9 December while plan validation receives 8 December.

##### 4. Diagnostic persistence and transaction behavior

For each candidate, reset L_ERR and call GET_PLAN_ERROR with the document and P_DATE. When the returned text is non-NULL, INSERT (DOC_NO, ERR_TEXT) into LOAN_EOD_CONTROL and COMMIT immediately. When the result is NULL, neither INSERT nor COMMIT executes for that candidate.

A worker processing three documents with diagnostics on the first and third writes two rows and executes two explicit commits. No error row is written for a successful validation.

The worker does not clear the result table, tag rows with a run ID, deduplicate earlier results or explicitly restrict the commits to an autonomous transaction. A COMMIT also commits other pending changes in the same transaction. There is no local exception handler; a failure on a later document can leave earlier diagnostics committed. The coordinator or task framework is responsible for the surrounding execution strategy.

##### 5. Relationship to other controls

This method stores diagnostic text rather than invoking R merely because GET_PLAN_ERROR returns non-NULL. In contrast, [do_plan_control](#do-plan-control) invokes R for a nonempty single-loan diagnostic, and the [coordinator](#do-loan-control-1) reports a nonempty result table after its task call.

**Source reference:** supplied LOAN_API Body, lines 5303–5359; Specification, lines 365–368.

**Signature**

```sql
procedure do_loan_control(p_oper_type varchar2 default null,
                            p_date      date default glbl.getsysdate,
                            p_min_rowid rowid,
                            p_max_rowid rowid);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Optional operation code; non-NULL requires matching history on the current logical date |
| `p_date` | IN | Reference date forwarded to GET_PLAN_ERROR; does not change the history-selection date |
| `p_min_rowid` | IN | Inclusive lower ROWID boundary in KRD_TEKLIF_DETAY |
| `p_max_rowid` | IN | Inclusive upper ROWID boundary in KRD_TEKLIF_DETAY |

**Dependencies:** GLBL, GLBL_FWK, KRD_TEKLIF_DETAY, LOAN_EOD_CONTROL_EXP, LOAN_OPERATION_HISTORY, LOAN_EOD_CONTROL; [get_plan_error](#get-plan-error). See [Dependency register](dependencies.md).

**Errors:** No explicit local R call for returned diagnostics; query, validation and INSERT/COMMIT failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="do-loan-status-control"></a>
#### do_loan_status_control

**Type:** Procedure

**Description**

Validates consistency between a loan's status and the account-balance categories exposed by LOAN_PORTFOLIO_LITE. It reports status violations rather than changing a status or transferring balances.

##### 1. Candidate portfolio selection

Require ACC_CLOSED_DATE IS NULL, PRODUCT_CODE NOT IN (50001), and matching branch, customer and main account using column = COALESCE(input, column). The three input values are therefore optional filters in practice, although they have no declared default. Passing NULL for all three can select the broader eligible portfolio rather than a single loan.

The combined absolute total of the ordinary and NPL components must be nonzero. The source uses ABS on each amount separately and then adds the terms, without NVL. A NULL component can make the total NULL and prevent selection.

##### 2. Balance categories

| Derived amount | Components |
|---|---|
| LOAN_BALANCE | MAIN, INT, OVD_MAIN, OVD_INT, OVD_CALC_INT, PEN_INT, PEN_MAIN, FROZEN_INT, FROZEN_PEN_INT, MAIN_TOP, INT_TOP, OVD_INT_TOP |
| LOAN_NPL_BALANCE | NPL_MAIN, NPL_OVD_MAIN, NPL_INT, NPL_OVD_INT, NPL_OVD_CALC_INT, NPL_PEN_INT, NPL_PEN_MAIN, NPL_FROZEN_INT, NPL_FROZEN_PEN_INT |
| TOP_AMOUNT | MAIN_TOP, INT_TOP, OVD_INT_TOP |
| MAIN_AMOUNT / INT_AMOUNT | Absolute values of the corresponding ordinary balance |

These are the exact selected components; the check does not include every possible account type defined elsewhere in LOAN_API. Positive and negative balances cannot cancel across components because ABS is applied before addition.

##### 3. Status decision sequence

The first matching IF/ELSIF condition invokes R with a GNI_MESSAGE result.

| Priority | Violation | Message key |
|---:|---|---|
| 1 | LOAN_STATUS is NULL | GNI_SYSTEM_KREDIT_STATUS |
| 2 | Status is not WOFF and LOAN_NPL_BALANCE is nonzero | GNI_SYSTEM_UMIDSIZ_SUB |
| 3 | Status is WOFF and LOAN_BALANCE is nonzero | GNI_SYSTEM_BALANS_SUB |
| 4 | Status is NORM and TOP_AMOUNT is nonzero | GNI_SYSTEM_NORM_STATUS |
| 5 | Status is OVER or OVER60 and MAIN_AMOUNT is nonzero | GNI_SYSTEM_OVER_STATUS |
| 6 | Status is OVER60 and INT_AMOUNT is nonzero | GNI_SYSTEM_OVER_STATUS |

If no condition matches, the current row passes this procedure's checks. There is no final whitelist validation for all possible non-NULL status codes.

##### 4. Illustrative scenarios

Assuming all other amount components are populated and zero:

- NORM with NPL_MAIN amount 100 triggers the second condition.
- WOFF with ordinary MAIN amount 100 triggers the third condition.
- OVER60 with ordinary interest amount 5 and no ordinary principal triggers the sixth condition.
- A completely zero portfolio balance is excluded by the cursor and is not tested for a missing status.

##### 5. Error handling and side effects

The per-row WHEN OTHERS handler invokes R again with branch-customer-main-account identity and SQLERRM. No explicit status update, DML, COMMIT or ROLLBACK occurs. Whether an error aborts further checks depends on R; the routine has no independent error-collection mechanism.

**Source reference:** supplied LOAN_API Body, lines 5361–5431; Specification, lines 371–373.

**Signature**

```sql
procedure do_loan_status_control(p_branch_no   in number,
                                   p_customer_no in number,
                                   p_loan_acc    in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_no` | IN | Optional branch filter; NULL removes restriction for non-NULL row values |
| `p_customer_no` | IN | Optional customer filter using COALESCE |
| `p_loan_acc` | IN | Optional main-account filter using COALESCE |

**Dependencies:** LOAN_PORTFOLIO_LITE, GNI_MESSAGE.GET_MESSAGE. See [Dependency register](dependencies.md).

**Errors:** Status/balance violations invoke R using configured message keys; per-row handler adds loan identity and SQLERRM. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="init-global-variables"></a>
#### init_global_variables

**Type:** Procedure

**Description**

Initializes the session's package-level loan records for a specified document. It avoids repeated lookups when the cached document matches, unless the caller explicitly requests a reset.

##### 1. Validate document and decide whether to reload

If P_DOC_NO is NULL, call M# with the null-document message, call S# with DOC_NO, and raise FINALIZE. Otherwise reload only when NVL(G_KTD.SENED_NO,'X') differs from P_DOC_NO or P_RESET is true. A NULL BOOLEAN reset does not force a reload. A matching document with P_RESET = FALSE keeps the existing package values; it does not verify freshness against current database records.

##### 2. Load related records in dependency order

| Global variable | Table | Lookup key |
|---|---|---|
| G_KTD | KRD_TEKLIF_DETAY | SENED_NO = P_DOC_NO |
| G_KTE | KRD_TEKLIF | TEKLIF_ID = G_KTD.TEKLIF_ID |
| G_KTS | KRD_TESIS | SENED_NO = G_KTD.SENED_NO |
| G_KOP | KRD_ODEME_PLAN | SENED_NO = G_KTD.SENED_NO |

Each SELECT * INTO requires exactly one row. Each lookup block catches all exceptions and invokes R with its table-specific invalid-record message. The routine loads the full records rather than a subset of fields.

For example, initialization for loan L1 followed by a database change to L1 and another initialization for L1 with reset FALSE continues using cached values, assuming no intervening reset. Calling with TRUE reloads all four records.

##### 3. Failure cleanup

The outer WHEN OTHERS clears G_KTD, G_KTE, G_KTS and G_KOP by assigning NULL, calls M# with the initialization error and SQLERRM, calls S#('DOC_NO') and raises FINALIZE. This handler also covers the explicit NULL-document exception raised in the executable block. Exact message accumulation and exception semantics depend on the external helpers and package declarations.

##### 4. State and transaction effects

No direct DML, COMMIT or ROLLBACK. The result is package/session state rather than an OUT parameter. Database rollback does not automatically restore package variables. Callers needing fresh values should request reset, as [UPDATE_PAYMENT_PLAN](#update-payment-plan) does. The literal X used for the cache comparison is not a validated document sentinel.

**Source reference:** Body lines 12313–12374.

**Signature**

```sql
Procedure init_global_variables(p_doc_no varchar2,
                                  p_reset  boolean default false);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Required loan document; determines cached context and lookup keys |
| `p_reset` | IN | TRUE forces full reload even when cached document matches; default FALSE |

**Dependencies:** KRD_TEKLIF_DETAY, KRD_TEKLIF, KRD_TESIS, KRD_ODEME_PLAN; package globals G_KTD/G_KTE/G_KTS/G_KOP; M#, S#, R and FINALIZE. See [Dependency register](dependencies.md).

**Errors:** Missing document or invalid lookup is routed through application helpers; outer handler clears all cached records and raises FINALIZE. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

### Functions

<a id="get-amount-by-range"></a>
#### get_amount_by_range

**Type:** Function

**Description**

Looks up a configured return amount for a loan operation, account type, tranche type and input amount. This function is a configuration resolver rather than an arithmetic fee calculator.

##### 1. Matching rules

The function selects RETURN_AMOUNT from LOAN_AMOUNT_RANGE_INFO using exact matches for OPER_TYPE and ACC_TYPE. A configuration with NULL TRANCHE_TYPE matches any requested tranche type; a non-NULL configured type must equal P_TRANCHE_TYPE. If the caller supplies NULL, only the generic NULL configuration can match.

The input amount defaults to zero for lookup purposes through NVL(P_AMOUNT,0). Both MIN_AMOUNT and MAX_AMOUNT are inclusive because the predicate uses BETWEEN. No rounding, interpolation, percentage calculation or priority ordering is applied.

##### 2. Result and configuration conflicts

Exactly one row must match. Its RETURN_AMOUNT is returned unchanged, except NULL becomes zero. A generic tranche row and a matching specific row are not ranked; if both match, the SELECT INTO raises TOO_MANY_ROWS. Adjacent ranges sharing an inclusive boundary can also conflict.

For example, a configured interval 0–100 with return amount 5 yields 5 for input 80. If a second matching interval 100–200 exists, input 100 matches both intervals. Such overlap must be resolved in configuration, not assumed to select the more specific row.

##### 3. Errors and data access

NO_DATA_FOUND and TOO_MANY_ROWS each invoke R with distinct configuration messages. Other failures invoke R with a general lookup message. There is no explicit fallback return in the exception handlers; the R implementation determines error propagation. The function only reads LOAN_AMOUNT_RANGE_INFO and contains no DML or transaction control.

**Source reference:** supplied LOAN_API Body, lines 1351–1372; Specification, lines 110–113.

**Signature**

```sql
function get_amount_by_range(p_oper_type    in varchar2,
                               p_acc_type     in varchar2,
                               p_tranche_type in varchar2 default null,
                               p_amount       in number) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Operation type selector |
| `p_acc_type` | IN | Loan account type |
| `p_tranche_type` | IN | Optional tranche type; generic NULL configurations also match |
| `p_amount` | IN | Input amount to compare against inclusive range bounds; NULL treated as zero |

**Returns:** Configured RETURN_AMOUNT as NUMBER; NULL return amount is converted to zero.

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="get-loan-amount"></a>
#### get_loan_amount

**Type:** Function

**Description**

Returns an aggregate monetary amount for the selected loan using one of three calculation modes. It distinguishes the balance across eligible linked accounts, collectible debt and amounts selected for payment allocation.

##### 1. Mode and common account selection

P_AMOUNT_TYPE is uppercased and stored in a VARCHAR2(20) variable. The accepted non-NULL modes are TOTAL, DEBT and DUE; other values invoke R. The NOT IN validation does not explicitly reject NULL.

The query joins CS_ACCOUNT to KRD_TEKLIF_DETAY by loan document number, with outer joins to LOAN_ACC_TYPES_PR by account type and KRD_PYM_ORDER by account type and the loan's PYM_ORDER_TYPE. Accounts must match P_DOC_NO and have a nonzero absolute net balance. The balance expression is:

`ABS(NVL(DAILY_CREDIT,0) - NVL(DAILY_DEBIT,0) + NVL(CREDIT,0) - NVL(DEBIT,0))`

The absolute value is taken per account before aggregation; opposite signed balances do not cancel each other. The function does not explicitly filter closed loan/account records or perform currency conversion. Configuration joins are expected to produce the intended cardinality; duplicated matches can contribute multiple times.

##### 2. Calculation modes

| Mode | Payable filter | Amount contributed |
|---|---|---|
| TOTAL | None | Absolute account balance |
| DEBT | NVL(IS_PAYABLE,'Y') = 'Y' | Absolute account balance |
| DUE | NVL(IS_PAYABLE,'Y') = 'Y' | Balance for BY_BALANCE; GET_PLAN_PAYMENT_AMOUNT for BY_SCHEDULE; zero otherwise |

For DUE, GET_PLAN_PAYMENT_AMOUNT receives the loan document, account type and supplied P_DATE. For TOTAL and DEBT, P_DATE does not select a historical balance: the source reads current CS_ACCOUNT balance fields. Even in DUE mode an account with zero current balance is excluded before its scheduled amount is considered.

##### 3. Operation-specific filter and configuration errors

When P_OPER_TYPE is non-NULL, an account passes only if the value appears in IN_LIST(LOAN_ACC_TYPES_PR.ALLOCATION_OPER_TYPE). This filter applies to all three modes, including TOTAL.

The outer query keeps only rows with a nonzero calculated amount. For those rows, a missing account-type configuration or (in DUE mode) missing payment-order parameter produces a NULL projected account type, which invokes R. A missing DUE payment-order row can instead yield a zero amount and be excluded before this validation; not every missing configuration therefore produces an error.

##### 4. Illustrative scenarios

Assume a loan has principal balance 1,000, interest balance 80 and nonpayable limit balance 500. Assume unique valid configuration rows and no operation filter. TOTAL is 1,580; DEBT is 1,080. If DUE uses a principal schedule amount of 200 and BY_BALANCE for interest, DUE is 280. These illustrative values depend on the stated configuration and are not database test results.

##### 5. Return and transaction effects

Accumulate the nonzero selected amounts and return NVL(total,0). An empty selection produces zero, which does not distinguish an unknown document from a document with no eligible balances. There is no direct DML, COMMIT or ROLLBACK and no local catch-all exception handler.

**Source reference:** supplied LOAN_API Body, lines 2177–2251; Specification, lines 170–174.

**Signature**

```sql
function get_loan_amount(p_doc_no      in varchar2,
                           p_amount_type in varchar2,
                           p_date        in date default glbl.getsysdate,
                           p_oper_type   in varchar2 default null)
    return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier used to select linked accounts |
| `p_amount_type` | IN | TOTAL, DEBT or DUE; normalized with UPPER |
| `p_date` | IN | Date passed to schedule-based DUE calculation; not a historical balance date for TOTAL/DEBT |
| `p_oper_type` | IN | Optional allocation-operation filter applied to account configuration |

**Returns:** NUMBER aggregate of the selected account amounts; zero when no amount is accumulated.

**Dependencies:** CS_ACCOUNT, LOAN_ACC_TYPES_PR, KRD_PYM_ORDER, KRD_TEKLIF_DETAY, IN_LIST; [get_plan_payment_amount](#get-plan-payment-amount).

**Errors:** Unsupported non-NULL amount mode or missing configuration for an included nonzero row invokes R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="get-offer-id"></a>
#### get_offer_id

**Type:** Function

**Description**

Allocates a new branch-and-month loan offer identifier using a persisted counter. It is a state-changing function with an autonomous transaction, rather than a read-only identifier lookup.

##### 1. Counter partition

The branch defaults to GLBL.GETSUBE and the date defaults to GLBL.GETSYSDATE. Format the supplied date as MMYYYY to obtain the monthly counter key. The counter is stored in KRD_TEKLIF_NO, matched by SUBE_KOD and AY.

##### 2. Allocate the next sequence

UPDATE the matching counter row, increasing TEKLIF_NO by one and capturing the resulting value through RETURNING INTO. If SQL%ROWCOUNT is less than one, INSERT a new row with the branch, counter 1 and month key; use 1 as the allocated sequence. No explicit locking beyond the UPDATE, duplicate-insert retry or unique-key handling is implemented in this function. Existing-row concurrency and first-row initialization depend on Oracle locking and the table's constraints.

##### 3. Identifier format

Concatenate LPAD(branch,3,'0'), the literal T, TO_CHAR(date,'mmyy'), and LPAD(sequence,5,'0').

| Component | Example |
|---|---|
| Branch | 007 |
| Type marker | T |
| Month and two-digit year | 1226 |
| Sequence | 00042 |
| Result | 007T122600042 |

For a new counter in that branch/month the illustrative first result is 007T122600001. The formatted widths are not independently validated; LPAD can shorten an input longer than its target width. The return buffer is VARCHAR2(20).

##### 4. Autonomous transaction semantics

PRAGMA AUTONOMOUS_TRANSACTION declares an independent transaction. The explicit COMMIT persists the counter allocation before returning the identifier. Rolling back the caller's outer loan operation does not undo this allocation, so gaps in offer numbers can occur. There is no explicit exception handler or retry; failures from lookup/update/insert, formatting or commit can propagate. No loan offer itself is inserted by this method.

**Source reference:** supplied LOAN_API Body, lines 3119–3140; Specification, lines 244–246.

**Signature**

```sql
Function get_offer_id(p_branch_id In Number Default Glbl.Getsube,
                        P_date      In Date Default Glbl.Getsysdate)
    Return Varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_id` | IN | Branch identifier used for the counter partition and three-character prefix |
| `P_date` | IN | Date determining MMYYYY counter partition and MMYY identifier segment |

**Returns:** VARCHAR2 newly allocated offer identifier.

**Dependencies:** KRD_TEKLIF_NO, GLBL.GETSUBE, GLBL.GETSYSDATE. See [Dependency register](dependencies.md).

**Errors:** No explicit application error handler; counter DML and formatting errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-loan-operations-and-controls)

---

<a id="domain-accounts-guarantees-and-closure"></a>
## Accounts, guarantees and closure

**Responsibility:** Manages loan-linked accounts, guarantees, collateral release, and closure activities.

[↑ API Index](#api-index)

### Procedures

<a id="create-account"></a>
#### create_account

**Type:** Procedure

**Description**

Creates configured loan-related accounts for a specific business operation, then synchronizes legacy account-reference fields in the facility and contract records with the LOAN_ACCOUNTS view.

##### 1. Contract, facility and accounting dimensions

Load one KRD_TEKLIF_DETAY row and one KRD_TESIS row by SENED_NO. Both lookup handlers report an error referencing KRD_TEKLIF_DETAY. Determine contract duration through GLBL_TARIH.DAYSBETWEEN(SOZLESME_TAR,BITME_TAR), obtain customer classification through GLBL_NAME.GET_CUSTOMER_NOVU_CODE and select one SP_FAIZ_GUN_TANIM_PR record where URUN_KSA contains KRD and duration lies inclusively between FAIZ_GUN_ILK and FAIZ_GUN_SON. Use NVL(GROUPED_PERIOD_ID,FID) as the matrix period. Missing/ambiguous period configuration invokes R with the duration and message GNI_2201_1_NOFTERMT.

##### 2. Select and evaluate account configurations

Read LOAN_ACC_TYPES_PR where ACC_TYPE equals NVL(P_ACC_TYPE,ACC_TYPE) and IN_LIST(CREATION_OPER_TYPE) contains P_OPER_TYPE. Process in CREATION_SEQUENCE_ID order. OVD_MAIN, OVD_INT and PEN account groups select matrix base OVD_MAIN; other groups select MAIN.

For every candidate, execute its configured CREATION_CONDITION in dynamic PL/SQL, defaulting NULL to 1=1. The block receives the contract record as LP, facility as LT, transaction FID as L_TX_FID and account type as L_ACC_TYPE through binds. It returns Y if the condition is true and N otherwise. Condition failure invokes R; false/NULL conditions skip account creation. A missing candidate set does not raise the commented-out no-configuration error.

##### 3. Resolve GL balance account and currency

If CURRENCY_SOURCE = LOCAL, use currency ID 1; otherwise use the contract's DOVIZ_KOD_LP. Call GET_GL_ACC_FROM_MATRIX with product code, customer type, period, resolved currency, base type and account type. This call passes explicit dimensions, not P_LOAN_DOC_NO. NULL returned balance account invokes R. Read its ACTIVE classification through GET_GL_ACC_ACTIVE_PASSIVE.

##### 4. Open the account with configured rates

Call GET_NEW_ACC with contract branch and customer, resolved balance account, currency, product, period, document, account type, transaction FID and description from ACC_TYPE_DESC. Pass the contract's current KREDI_HESAP_NO as the main-account link; detail code and commission interest rate are NULL.

| Account group / GL classification | Credit rate | Debit rate |
|---|---|---|
| MAIN or OVD_MAIN, P | FAIZ_ORAN | NULL |
| MAIN or OVD_MAIN, A | NULL | FAIZ_ORAN |
| Other combinations | NULL | NULL |

For example, an eligible MAIN group account classified A on a contract with annual interest 12 receives debit rate 12 and no explicit credit rate. The routine itself does not calculate or post interest.

Append a record containing branch, customer, returned account number and account type to the output collection. Other fields of G_LOAN_ACCOUNTS_REC_TYPE are not populated by this method.

##### 5. Synchronize loan references

Only when at least one account was created, iterate LOAN_ACCOUNTS rows for the document. Update KRD_TESIS with corresponding account references: principal, interest, overdue principal/interest, calculated overdue and penalty interest, collection accounts, frozen accounts, transit accounts, partner payment, NPL variants, virtual interest and commission. Examples of exact mappings:

| KRD_TESIS target | LOAN_ACCOUNTS source |
|---|---|
| KREDI_HESAP_NO | MAIN_ACC |
| FAIZ_HESAP_NO | INT_ACC |
| TAKIP_HESAP_NO | OVD_MAIN_ACC |
| TAKIP_AFAIZ_HESAP_NO | OVD_INT_ACC |
| TAKIP_HFAIZ_HESAP_NO | OVD_CALC_INT_ACC |
| CERIME_HESAP_NO | PEN_MAIN_ACC |
| KREDI_HESAP_NO_TRS | MAIN_TRS_ACC |
| FAIZ_HESAP_NO_TRS | INT_TRS_ACC |
| NPL_KR_HESAP_NO | NPL_MAIN_ACC |
| FAIZ_HESAP_NO_VIRT | INT_VIRT_ACC |
| KOM_HESAP_NO | COM_ACC |

The full UPDATE assigns all listed source fields directly, including NULLs. KRD_TEKLIF_DETAY.KREDI_HESAP_NO and LIMIT_HESAP_NO are also assigned from MAIN_ACC and LIM_ACC. Each update uses the document as predicate; there is no affected-row check. The code does not refresh the original L_INFO record inside the creation loop after creating MAIN.

##### 6. Output, failure and transaction scope

Assign the initialized collection to P_CREATED_ACC at completion (empty if no account is created). Per-candidate exceptions are reported with account type, product, customer type, period, currency, SQLERRM and error backtrace. No explicit COMMIT or ROLLBACK. Account creation is delegated to GET_NEW_ACC and the facility/contract updates are direct DML; the caller manages their consistency.

**Source reference:** supplied Body lines 4737–4948; Specification lines 329–333.

**Signature**

```sql
procedure create_account(p_doc_no      in varchar2,
                           p_oper_type   in varchar2,
                           p_acc_type    in varchar2 default null,
                           p_tx_fid      in number,
                           p_created_acc out g_loan_accounts_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_oper_type` | IN | Operation code matched against each account type's CREATION_OPER_TYPE list |
| `p_acc_type` | IN | Optional exact account type; NULL allows all matching configured types |
| `p_tx_fid` | IN | Transaction context passed to condition evaluation and account creation |
| `p_created_acc` | OUT | Collection of created account records with branch, customer, account and type |

**Dependencies:** KRD_TEKLIF_DETAY, KRD_TESIS, SP_FAIZ_GUN_TANIM_PR, LOAN_ACC_TYPES_PR, LOAN_ACCOUNTS, GLBL_TARIH, GLBL_NAME, GNI_MESSAGE, DBMS_UTILITY; [get_gl_acc_from_matrix](#get-gl-acc-from-matrix), [get_new_acc](#get-new-acc). See [Dependency register](dependencies.md).

**Errors:** Contract/facility/period lookup, condition failure, missing matrix account and account-creation exceptions invoke R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="do-loan-collateral-out"></a>
#### do_loan_collateral_out

**Type:** Procedure

**Description**

Releases eligible collateral linked to a loan, provided no other active loan relationship still requires the same collateral. For monetary collateral categories it creates an EOD accounting transaction; for personal guarantees it closes the relevant records without the journal branch. Deposit collateral additionally triggers an account-block release request.

##### 1. Collateral selection and type normalization

The cursor combines eight collateral sources through UNION ALL. It uses each source's FID, automatic-release flag, branch, accounting customer, amount, currency and closure date, with deposit-specific block and account identifiers.

| Type | Source table | Amount | Currency |
|---|---|---|---|
| A1 | KRD_SCOR_REAL_ESTATE_C | NVL(BAZAR_DEYER,0) | BAZAR_CURR |
| B1 | KRD_SCOR_AUTO_C | NVL(BAZAR_DEYER,0) | BAZAR_CURR |
| D1 | KRD_SCOR_ESYA_C | NVL(BAZAR_DEYER,0) | NVL(CURRENCY_TEM,CURRENCY_BAZ) |
| C1 | KRD_SCOR_EMANET_C | NVL(GIROVDAKI_MEBLEG,0) | CURRENCY |
| B2 | KRD_SCOR_QARANT_C | NVL(MIKTAR,0) | CURRENCY |
| E1 | KRD_SCOR_SEHMLER_C | NVL(BAZAR_DEYER_CEM,0) | 1 |
| B3 | KRD_SKOR_GIROV_OTHER_C | NVL(TOTAL_PRICE,0) | CURRENCY |
| YY | KRD_SCOR_ZAMIN_C | 0 | CURRENCY |

Join the combined records to KRD_SCOR_TEMINAT_ALAKA_C by collateral FID. Require the relationship's SENED_NO to match the requested loan, NVL(source CLOSE_DATE, relationship CLOSED_DATE) to be NULL, and NVL(EOD_AUTO_OUT,'Y') = 'Y'. Although the join is written as LEFT JOIN, the document predicate requires a matching relationship.

Resolve the collateral subaccount as MAX(CS_ACCOUNT.ACCOUNT_SUB) for the accounting customer, branch, currency and BANK_ACCOUNT equal to the collateral account configured in KRD_TEMINAT_TIP_PR (column ALC_HESAP_NO). The lookup does not explicitly exclude closed accounts or enforce a non-NULL result.

##### 2. Shared collateral protection

For each selected collateral FID, count relationships with a different SENED_NO and NULL CLOSED_DATE. Only a zero count enters the release branch. A collateral asset still linked to another open loan is left untouched by this routine, including the relationship to the requested document.

For example, collateral linked to loans L1 and L2 is not released when processing L1 while L2's relationship remains open. If no other open relationship remains, the accounting and closure logic can proceed.

##### 3. Accounting for non-YY collateral

Resolve the EOD caller with GLBL_EOD.GETCALLERID('KRD_GIROV_CIKIS'), obtain a transaction FID from TRN_BROKER and register the operation using the collateral branch. SETTXDETAILS receives:

| Field | Value |
|---|---|
| Debit branch / customer / subaccount | Collateral branch / MUX_CUSTOMER_NO / resolved TEM_EK_NO |
| Credit branch / customer / subaccount | Same branch / 99490 / 9000 + collateral currency ID |
| Currency | GLBL_CCY.TO_CCY_MB(currency ID) |
| Foreign amount | Collateral amount |
| Local amount | Collateral amount × GLBL_CCY.GET_CUR_RATE(converted currency) |
| Book | KRTEM2 |

Build a dynamic SELECT from DUAL for voucher creation, with OPTION_KOD_PR = 3, old amount/currency zero, state I, logical date, collateral type and release description. Call PA_API#.CREATE_J_WSQL and MM_ACCOUNTING#.POST_JOURNAL. Set transaction state CLOSED when the returned error number equals zero; otherwise set ERR. The supplied procedure does not stop or explicitly raise solely on a nonzero posting return code before proceeding to the record updates. The voucher definition determines the actual journal lines; the transaction summary is not an independently verified journal mapping.

Type YY bypasses this entire accounting branch.

##### 4. Close collateral and release deposit blocks

Set CLOSE_DATE to the logical business date in the source table associated with the selected type, by collateral FID. For C1, also iterate open CS_ACCOUNT records with IBAN equal to the deposit collateral's ACCOUNT_NO. Call BLOKE_API.BLOKE_KOY_KALDIR with B_H_I = BI, the collateral amount, original BLOK_FID, current transaction FID, collateral reference and PH_API.GET_PARAMETER('LOAN_BLOCK'). The returned error number is not explicitly tested after this call.

Finally update KRD_SCOR_TEMINAT_ALAKA_C.CLOSED_DATE for all rows matching TEM_FID, not just the requested document. No row-count checks are performed. The historical OAPI_LOAN collateral operation at the end of the branch is commented out and is not an active call.

##### 5. Transaction and exception behavior

The procedure directly updates collateral and relationship tables and delegates journal creation/posting and block release. It has no explicit COMMIT or ROLLBACK. Its per-collateral WHEN OTHERS handler invokes R with SQLERRM, document, collateral FID and type. No explicit loan-closure or zero-debt test is present inside this routine; the calling workflow must establish that release is appropriate. The behavior of delegated services and the error helper has not been runtime-tested.

**Source reference:** supplied LOAN_API Body lines 6086–6353; Specification line 385.

**Signature**

```sql
procedure do_loan_collateral_out(p_doc_no in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number used to select open collateral relationships and check sharing with other loans |

**Dependencies:** KRD_SCOR_TEMINAT_ALAKA_C, eight collateral source tables, KRD_TEMINAT_TIP_PR, CS_ACCOUNT, GLBL_EOD, TRN_BROKER, GLBL_CCY, PA_API#, MM_ACCOUNTING#, BLOKE_API, PH_API. See [Dependency register](dependencies.md).

**Errors:** Per-collateral exceptions invoke R with document and collateral context; nonzero posting return marks ERR without an explicit stop in this wrapper. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="do-guarantee-out"></a>
#### do_guarantee_out

**Type:** Procedure

**Description**

Initiates the KRD2220 guarantee closure/release operation for eligible matured guarantee facilities. It selects by facility identity and delegates actual closure accounting to the guarantee-operation API.

##### 1. Eligible facilities

Join KRD_TESIS and KRD_TEKLIF_DETAY by SENED_NO. Require an active contract (KDATE IS NULL), NVL(LCLG_LOCAL_INTERNATIONAL,0) in (1,2), facility product code matching '7%', and VADE_TAR on or before GLBL.GETSYSDATE. Apply optional branch, customer and main-account filters using column = NVL(input,column). NULL inputs do not restrict the corresponding non-NULL column values.

##### 2. Balance-dependent eligibility

Refresh absolute principal and interest account balances with GLBL_BAKIYE.REAL_BALANCE.

| Principal balance | Interest balance | Execute closure request? |
|---|---|---|
| Nonzero | Any | Yes |
| Zero | Zero | Yes |
| Zero | Nonzero | No |

The explicit condition is principal != 0 OR (principal = 0 AND interest = 0). It is not a requirement that both balances be zero. NULL comparisons follow PL/SQL conditional logic.

##### 3. Prepare guarantee operation

Allocate a transaction FID and call APEX_KRD2220_0_API_P.INS_KRD2220_0. Pass the facility branch/customer/main account, product and currency, principal balance (NVL to zero), option code 2, contract number as CIK_MEKTUP, logical date, original facility and maturity dates, interest rate, state I, commission-plan flag and remaining commission amount NVL(KR_KOM_GELIR,0) minus NVL(KR_KOM_GELIR_ODE,0). Current balance parameter is zero; explicit payment-account and block-amount parameters are NULL.

Call TRN_BROKER.STARTTX followed by KRD2220_0_API.JUSTDOIT using the same FID. The supplied procedure does not directly update the loan closure date, guarantee records or journal entries.

##### 4. Error and transaction scope

The per-facility WHEN OTHERS calls R with branch/customer/account and SQLERRM. No explicit COMMIT or ROLLBACK is present. Actual guarantee closure and transaction handling are delegated to KRD2220. Compare [do_non_cash_loan_close](#do-non-cash-loan-close), which uses different eligibility criteria and supplies payment/block information.

**Source reference:** Body lines 7962–8060; Specification lines 445–447.

**Signature**

```sql
Procedure do_guarantee_out(p_branch_id   In Number Default Null,
                             p_customer_no In Number Default Null,
                             p_loan_acc    In Number Default Null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_id` | IN | Optional branch filter |
| `p_customer_no` | IN | Optional customer filter |
| `p_loan_acc` | IN | Optional facility principal subaccount filter |

**Dependencies:** KRD_TESIS, KRD_TEKLIF_DETAY, GLBL_BAKIYE, TRN_BROKER, APEX_KRD2220_0_API_P, KRD2220_0_API. See [Dependency register](dependencies.md).

**Errors:** Per-facility exceptions invoke R with account identity and SQLERRM. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="do-loan-close-with-collateral-out"></a>
#### do_Loan_Close_With_Collateral_Out

**Type:** Procedure

**Description**

Performs automatic loan-account closure and matured credit-line limit correction for one document. Despite the public method name, the collateral-release calls are commented out in the supplied body; active collateral release is not performed by this procedure.

##### 1. Portfolio and closure eligibility

Read LOAN_PORTFOLIO_LITE for the exact requested document. Require ACC_CLOSED_DATE to be NULL or equal to the logical date; exclude documents already present in LOAN_EOD_AUTO_CLOSE for that date. For OV and KK loans, additionally exclude any matching pending limit-change history (GNI_STATUS = WAIT_PC and STATE = I).

Calculate LOAN_AMOUNT as the sum of absolute amounts for ordinary principal/interest, overdue principal/interest, calculated overdue interest, penalties, partner principal, TOP accounts, frozen interest, corresponding NPL categories and fund principal/interest. The expression does not NVL individual components. A NULL component can make the sum NULL. It is not a universal sum of every linked account type.

Select a candidate when either ABS(LOAN_AMOUNT) + ABS(LIM_AMOUNT) = 0, or LOAN_TYPE = KX, END_DATE <= logical date and ABS(LIM_AMOUNT) > 0. The matured KX branch can qualify even with remaining loan debt.

##### 2. Limit correction for KX

For a selected KX loan with nonzero absolute limit, obtain a FID, build a journal pair and call DO_JOURNAL_ENTRY with POST (default EOD flag) and hardcoded caller 9186.

| Side | Account | Amount |
|---|---|---|
| Debit | COUNTER_FOR_ACTIVE_ACC from GLBL_HESAP.GET_ACCOUNT_PR; subaccount 9000 + currency ID | ABS(LIM_AMOUNT) |
| Credit | Loan customer and limit subaccount | ABS(LIM_AMOUNT) |

Both sides use the loan branch and description CLOSE LIMIT. Create I-mode LIMIT_CORRECTION history using the logical date and FID. Increase KRD_TEKLIF_DETAY.GERI_ALINAN_TUTAR by the original signed LIM_AMOUNT (not its absolute value). The inner limit exception handler invokes R with Lim context.

##### 3. Close the loan when debt is zero

Only if the original selected LOAN_AMOUNT equals zero, proceed to closure. When ACC_CLOSED_DATE is NULL, call CHANGE_ACCOUNT_STATUS(document,'C'), set KRD_TEKLIF_DETAY.KDATE and KRD_FON_VERILME.CLOSE_DATE to the logical date, then create a new EOD transaction registered with the LOAN_CLOSE caller, branch 801 and description Loan close. Set the transaction state CLOSED and create I-mode AUTO_CLOSE history.

If the account was already closed on the logical date, skip those account/contract/history steps. In either zero-debt case insert LOAN_EOD_AUTO_CLOSE with date, document, branch, customer and main account.

Illustration: a matured KX with limit 500 and zero selected debt enters both the limit correction and closure paths. A matured KX with limit 500 and remaining selected debt 100 enters only the limit correction path. The procedure does not recompute the cursor's LOAN_AMOUNT after posting.

##### 4. Collateral-release scope

The call to DO_LOAN_COLLATERAL_OUT and the update of KRD_SCOR_TEMINAT_ALAKA_C.CLOSED_DATE are both inside a block comment. They are not active. The separate [do_loan_collateral_out](#do-loan-collateral-out) method documents that workflow. Do not infer automatic collateral release from this procedure's name.

##### 5. Transactions and errors

Commit after each selected cursor iteration. The outer per-row exception handler invokes R with account identity and SQLERRM; no explicit ROLLBACK appears. If R raises, execution does not reach that iteration's commit; otherwise the code can reach it. Actual account closure and journal behavior are delegated.

**Source reference:** Body lines 8206–8370; Specification line 449.

**Signature**

```sql
procedure do_Loan_Close_With_Collateral_Out(p_doc_no in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Required exact loan document number; NULL is not a batch wildcard |

**Dependencies:** LOAN_PORTFOLIO_LITE, LOAN_EOD_AUTO_CLOSE, LOAN_TRANCHE_LIMIT_CHANGES_HISTORY, KRD_TEKLIF_DETAY, KRD_FON_VERILME, GLBL_EOD, GLBL_HESAP, TRN_BROKER; [do_journal_entry](#do-journal-entry), [create_loan_history](#create-loan-history), [change_account_status](#change-account-status). See [Dependency register](dependencies.md).

**Errors:** Limit and per-loan exceptions invoke R; no explicit rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="do-non-cash-loan-close"></a>
#### do_non_cash_loan_close

**Type:** Procedure

**Description**

Initiates closure of matured non-cash loan facilities (KREDIT_KHAT = QN) through the KRD2220 operation workflow. It does not require the principal balance to be zero before preparing the operation.

##### 1. Select eligible facilities

Join KRD_TESIS and KRD_TEKLIF_DETAY by SENED_NO. Require KDATE IS NULL, credit-line type QN, facility maturity VADE_TAR <= P_DATE and document matching NVL(P_DOC_NO,SENED_NO). Although P_DOC_NO has no default, explicitly passing NULL broadens the selection.

Exclude a facility when any linked CS_ACCOUNT record, joined to LOAN_ACC_TYPES_PR, belongs to account group INT, INT_TRS, OVD_INT or PEN and has a nonzero signed net balance including daily movements. This is an account-by-account existence check, not a net sum across interest accounts. No explicit closed-account filter is applied in this subquery. Other account groups are not part of this exclusion.

##### 2. Resolve principal and blocked amount

Read the absolute current principal balance via GLBL_BAKIYE.REAL_BALANCE. If facility BLOK_HESAP_NO is non-NULL, take BLOCKED_AMOUNT from the contract; otherwise use zero. NVL is applied to both amounts when preparing the operation. No actual block balance is queried here.

Example: a matured QN facility with principal balance 1,000, no nonzero interest-group balances and a configured blocked amount of 300 can be passed to KRD2220 with amount 1,000 and block amount 300. A nonzero PEN account excludes it. These are illustrative selection outcomes, not confirmation of actual closure.

##### 3. Prepare and execute closure

Allocate a FID and call APEX_KRD2220_0_API_P.INS_KRD2220_0 with option code 2, state I, principal amount, facility account/customer/branch, contract number, product, currency, original facility and maturity dates and interest rate. Pass remaining commission as NVL(KR_KOM_GELIR,0) minus NVL(KR_KOM_GELIR_ODE,0), the commission-plan flag, payment branch/subaccount from ODENIS fields and facility customer number as payment customer. Pass the calculated block amount and set the new maturity and new rate to the existing facility maturity and contract interest rate.

Then call TRN_BROKER.STARTTX and KRD2220_0_API.JUSTDOIT with that FID. P_DATE is used for operation dating and selection; the balance helper is called without a historical-date argument.

##### 4. Compare guarantee closure and transaction effects

Unlike DO_GUARANTEE_OUT, this method uses QN and the absence of nonzero interest-group balances rather than local/international guarantee classification and the two scalar balance condition. It supplies payment-account and block details. It contains no explicit direct closure DML, COMMIT or ROLLBACK. Per-facility exceptions invoke R with account identity and SQLERRM. The KRD2220 package determines posting, block treatment and final closure.

**Source reference:** Body lines 8372–8487; Specification lines 451–452.

**Signature**

```sql
Procedure do_non_cash_loan_close(p_doc_no in varchar2,
                                   p_Date   In Date Default Glbl.Getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Document filter; explicitly passing NULL allows all otherwise eligible QN facilities |
| `p_Date` | IN | Maturity cutoff and transaction date; defaults to logical business date |

**Dependencies:** KRD_TESIS, KRD_TEKLIF_DETAY, CS_ACCOUNT, LOAN_ACC_TYPES_PR, GLBL_BAKIYE, TRN_BROKER, APEX_KRD2220_0_API_P, KRD2220_0_API; [do_guarantee_out](#do-guarantee-out). See [Dependency register](dependencies.md).

**Errors:** Per-facility exceptions invoke R with branch/customer/account and SQLERRM. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="change-account-status"></a>
#### change_account_status

**Type:** Procedure

**Description**

Requests opening or closing of all eligible accounts linked to a loan, then invokes an overdraft-category status update when the contract is of type OV. It is an account-status wrapper, not a direct change to KRD_TEKLIF_DETAY.LOAN_STATUS or KDATE.

##### 1. Load contract and normalize action

Assign UPPER(P_STATUS) to a VARCHAR2(1) local variable. Read exactly one KRD_TEKLIF_DETAY record by SENED_NO = P_DOC_NO. NO_DATA_FOUND invokes R with a loan-not-found message; other lookup errors invoke R with a generic search message. A multi-character normalized action can fail during local initialization before the executable block.

##### 2. Linked account processing

Select CS_ACCOUNT records whose LOAN_DOC_NO matches the loaded document and ACC_TYPE != PYMT. The query does not restrict balances, currency, existing closure status or tranche number. NULL account types do not satisfy the inequality.

| Normalized action | Delegated account operation |
|---|---|
| O | GLBL_HESAP.HESAPNO_AC |
| C | GLBL_HESAP.HESAPNO_KAPA |
| Other or NULL | R with accepted-action message, if the loop is entered |

Pass each account's branch, account number and subaccount, receiving PRESULT into L_ERR. The source does not inspect L_ERR after either call. The action validation occurs inside the loop; if no qualifying accounts exist, an unsupported one-character action may pass without that error. The cursor has no explicit ordering.

Example: for a document with MAIN, INT and PYMT accounts, action C requests closure of MAIN and INT only. Whether the services accept closure of accounts with nonzero balances is not determined by this wrapper.

##### 3. Overdraft category synchronization

After account iteration, if KREDIT_KHAT = OV, call LOAN_CATEGORY_API.CHANGE_OV_STATUS with the contract's MUSTERI_NO. The category call is customer-scoped and does not receive the requested action or document number. It also occurs when the account cursor is empty, provided execution reaches it.

##### 4. Transaction scope

No explicit DML, COMMIT or ROLLBACK is present in the wrapper. Effects and error behavior of account and category services belong to their own implementations. The routine does not check returned account-service error codes or establish that all status changes succeed. See [do_Loan_Close_With_Collateral_Out](#do-loan-close-with-collateral-out) for a caller that separately updates contract closure records.

**Source reference:** Body lines 9051–9088.

**Signature**

```sql
procedure change_account_status(p_doc_no in varchar2,
                                  p_status in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_status` | IN | Case-normalized one-character action O (open) or C (close); validated inside account loop |

**Dependencies:** KRD_TEKLIF_DETAY, CS_ACCOUNT, GLBL_HESAP.HESAPNO_AC, GLBL_HESAP.HESAPNO_KAPA, LOAN_CATEGORY_API.CHANGE_OV_STATUS. See [Dependency register](dependencies.md).

**Errors:** Contract lookup errors and invalid action inside a nonempty account loop invoke R; dependent exceptions propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

### Functions

<a id="get-gl-acc-active-passive"></a>
#### get_gl_acc_active_passive

**Type:** Function

**Description**

Retrieves the stored active/passive classification of a general-ledger account. It is a configuration read, not a classification inferred from account balance or transaction direction.

##### 1. Lookup and returned classification

Select ACTIVE from GL_ACCOUNT_DEFINE where ACCOUNT_NO = P_ACC_NO. Exactly one row must match. Return the stored value unchanged, including NULL if configured that way. The supplied implementation does not translate ACTIVE into labels or validate a fixed set of classification codes.

##### 2. Result cache and dependencies

The function is declared RESULT_CACHE. Oracle can reuse eligible cached results for the same input and invalidates dependent cached results according to its result-cache dependency rules. This does not imply the classification is permanently fixed or independently validated.

##### 3. Errors and effects

Missing account, duplicate account and other lookup errors invoke distinct R messages with the account number. No fallback return is explicitly supplied in the handlers. No DML or transaction control.

**Source reference:** supplied Body lines 2727–2747; Specification line 215.

**Signature**

```sql
function get_gl_acc_active_passive(p_acc_no in varchar2) return varchar2 result_cache;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_acc_no` | IN | GL account number matched against GL_ACCOUNT_DEFINE.ACCOUNT_NO |

**Returns:** Stored ACTIVE classification as VARCHAR2; can be NULL.

**Dependencies:** GL_ACCOUNT_DEFINE. See [Dependency register](dependencies.md).

**Errors:** Missing, duplicate or failed account lookup invokes R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="get-gl-acc-from-matrix"></a>
#### get_gl_acc_from_matrix

**Type:** Function

**Description**

Resolves a GL account using the product/accounting matrix. The method identifies a matrix row from product, customer category, period, currency and principal/overdue base, then selects the column associated with the requested loan account type.

##### 1. Resolve the matrix dimensions

P_BASE_TYPE must be MAIN or OVD_MAIN; the NOT IN check does not explicitly reject NULL. Start with the supplied product code, customer type, period and currency.

If P_LOAN_DOC_NO is provided, overwrite all four dimensions from the loan's MAIN account by joining CS_ACCOUNT.ACCOUNT_ID to GL_SEGMENT_DEFINE.FID and GL_SEGMENT_DEFINE.PRODUCT_ID to SP_URUN_PR.FID. Fetch the loan maturity date from KRD_TEKLIF_DETAY separately and obtain the logical business date via GLBL.GETSYSDATE. Both lookups require one row; exceptions invoke R. The supplied base type does not change the MAIN account used to derive these dimensions.

Without a document, the explicit dimensions remain in use and the local maturity/business dates remain NULL.

##### 2. Select exactly one matrix record

Query GL_URUN_HESAP_PR with the following predicates:

| Dimension | Matching rule |
|---|---|
| Product | SP_URUN_PR.FK_ID when GET_GL_VALUE('MATRIX_WITH_MAIN_PRODUCT_ID') = 'Y'; otherwise SP_URUN_PR.FID, selected by URUN_KOD |
| Customer type | MUSTERI_NOVU_LP = resolved customer type |
| Period | MUDDET_NOVU_LP = resolved period ID |
| Currency category | URUN_DOVIZ = MV for currency ID 1; XV otherwise (including NULL) |
| Base | NEZ_HES IS NOT NULL for MAIN; NEZ_HES IS NULL for OVD_MAIN |

The product subquery uses IN, not a first-row preference. Zero or multiple matching matrix records are reported as configuration errors. There is no fallback to a less specific matrix.

##### 3. Account-type mapping

The following groups show every supported account-type selector and its target matrix column. Selectors are used as written in the code, without case normalization.

| P_ACC_TYPE | GL_URUN_HESAP_PR column |
|---|---|
| MAIN_RES_EXPENSE | I_FN_HESAP |
| LIM_RES_EXPENSE | LIM_EHT_GID_HES |
| MAIN_RES | ADI_EHT_FON |
| MAIN_PURP_RES | MAQ_EHT_FON |
| INT_RES | ADI_FAIZ_EHT |
| PEN_RES | CER_FAIZ_EHT |
| INT_INCOME | INC_ACC_FOR_EXPIRED or FAIZ_GEL_HES |
| INT_EXPENSE | FAIZ_GID_HES |
| PEN_MAIN_INCOME | FAIZ_CER_HES |
| INT_TRZ | FAIZ_TRZ_HES |
| FUTURE_INCOME | FUTURE_INCOME |
| LIM | KR_XATTI_HES |
| MAIN, OVD_MAIN | HESAP_NO |
| INT, OVD_INT | FAIZ_OHD_HES |
| OVD_CALC_INT, PEN_MAIN, PEN_INT | CER_FAIZ_OHD_HES |
| MAIN_TOP | MAIN_TOP |
| INT_TOP | INT_TOP |
| OVD_INT_TOP | OVD_INT_TOP |
| FROZEN_INT | DON_FAIZ_OHD_HES |
| FROZEN_PEN_INT | DON_CER_FAIZ_OHD_HES |
| LP_MAIN | MK_HES |
| MAIN_TRS | MAIN_TRS |
| INT_TRS, TRS_CALC_INT | INT_TRS |
| NPL_MAIN, NPL_MAIN_TRS | UMD_KR_BALANSK_HES |
| NPL_OVD_MAIN | UMD_TK_BALANSK_HES |
| NPL_INT, NPL_INT_TRS, NPL_TRS_CALC_INT | UMD_FZ_BALANSK_HES |
| NPL_OVD_INT | UMD_TKA_BALANSK_HES |
| NPL_OVD_CALC_INT | UMD_TKH_BALANSK_HES |
| NPL_PEN_MAIN | UMD_CER_BALANSK_HES |
| NPL_PEN_INT | UMD_TKV_BALANSK_HES |
| NPL_FROZEN_INT | UMD_D_FZ_BALANSK_HES |
| NPL_FROZEN_PEN_INT | UMD_D_TKH_BALANSK_HES |
| NPL_OVD_INT_TOP | UMD_TKA_TOP_BALANSK_HES |
| NPL_INT_TOP | UMD_FZ_TOP_BALANSK_HES |
| NPL_MAIN_TOP | UMD_TK_TOP_BALANSK_HES |
| NPL_LP_MAIN | UMD_MK_HES |
| NPL_LP_PART_PYMT | NPL_LP_PART_PYMT |
| NPL_LP_PART_MAIN | NPL_LP_PART_MAIN |
| INT_VIRT | INT_VIRT |
| INT_COM | INT_COM |
| COM | KOM_OHD_HES |
| FEE | FEE |
| OFF_COUNTER_FOR_ACTIVE | GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_ACTIVE_ACC') |

OFF_COUNTER_FOR_ACTIVE still requires the preceding matrix lookup to succeed, although its returned account comes from the separate parameter accessor.

##### 4. Interest-income maturity rule

For INT_INCOME, use INC_ACC_FOR_EXPIRED when the local logical date is greater than or equal to the loan maturity date. Otherwise use FAIZ_GEL_HES. If no document is supplied, the date comparison is NULL and the ordinary income-account branch is used. For example, assuming the same resolved matrix, a loan maturing on the logical date uses the expired-income column; a future maturity uses the ordinary income column.

##### 5. Return, errors and result-cache considerations

The selected account is returned without an explicit non-NULL check; an empty configured column can therefore yield NULL. An unrecognized account type invokes R. The outer WHEN OTHERS adds document and resolved dimension context plus SQLERRM. No direct DML, COMMIT or ROLLBACK.

The signature includes RESULT_CACHE, while the document-based income selection also depends on GLBL.GETSYSDATE. A business-date change is not an explicit input argument; the cache behavior of that date source and the surrounding dependencies should be considered when validating date-sensitive results. No runtime cache test is claimed.

**Source reference:** supplied Body lines 2749–2935; Specification lines 217–223.

**Signature**

```sql
function get_gl_acc_from_matrix(p_product_code in number default null,
                                  p_cust_type    in number default null,
                                  p_period_id    in number default null,
                                  p_currency_id  in number default null,
                                  p_base_type    in varchar2,
                                  p_loan_doc_no  in varchar2 default null,
                                  p_acc_type     in varchar2) return varchar2 result_cache;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_product_code` | IN | Product code for matrix selection; overwritten by MAIN account dimensions when document supplied |
| `p_cust_type` | IN | Customer classification dimension; overwritten for document lookup |
| `p_period_id` | IN | Period classification dimension; overwritten for document lookup |
| `p_currency_id` | IN | Currency identifier; 1 maps to MV, otherwise XV |
| `p_base_type` | IN | MAIN or OVD_MAIN; controls NEZ_HES predicate |
| `p_loan_doc_no` | IN | Optional document number for dimension and maturity lookup |
| `p_acc_type` | IN | Exact account-type selector determining returned matrix column |

**Returns:** VARCHAR2 selected GL account number; may be NULL if the configured field is NULL.

**Dependencies:** CS_ACCOUNT, GL_SEGMENT_DEFINE, SP_URUN_PR, KRD_TEKLIF_DETAY, GL_URUN_HESAP_PR, GLBL, GLBL_HESAP; [get_gl_value](#get-gl-value). See [Dependency register](dependencies.md).

**Errors:** Invalid base/account type, missing or ambiguous dimension/matrix rows and other lookup failures invoke R with context. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="get-account-feature"></a>
#### get_account_feature

**Type:** Function

**Description**

Retrieves the stored ACCOUNT_FEATURE of a specific account in CS_ACCOUNT.

##### 1. Lookup identity

Match ACCOUNT_NO and ACCOUNT_SUB exactly to the supplied values. Match BRANCH_ID to NVL(P_BRANCH_NO,BRANCH_ID), so a NULL branch allows matching rows across branches with non-NULL branch identifiers. The SELECT INTO must yield exactly one row. It does not filter account closure, loan document or account type.

##### 2. Result and exception fallback

Return the column value unchanged using CS_ACCOUNT.ACCOUNT_FEATURE%TYPE. WHEN OTHERS returns NULL for every lookup exception, including no row or multiple rows. A stored NULL is indistinguishable from a failed lookup. For example, two branches containing the same account/subaccount can yield NULL when branch is omitted even if both have a feature assigned.

##### 3. Effects

Read-only direct implementation; no DML or explicit transaction control.

**Source reference:** Body lines 4391–4408; Specification lines 304–307.

**Signature**

```sql
function get_account_feature(p_branch_no   number,
                               p_account_no  number,
                               p_account_sub number)
    return cs_account.account_feature%type;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_no` | IN | Optional branch filter; NULL permits all non-NULL branch identifiers |
| `p_account_no` | IN | Exact CS_ACCOUNT.ACCOUNT_NO |
| `p_account_sub` | IN | Exact CS_ACCOUNT.ACCOUNT_SUB |

**Returns:** Stored CS_ACCOUNT.ACCOUNT_FEATURE value or NULL on any caught lookup exception.

**Dependencies:** CS_ACCOUNT. See [Dependency register](dependencies.md).

**Errors:** All lookup exceptions are suppressed and return NULL. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="get-new-acc"></a>
#### get_new_acc

**Type:** Function

**Description**

Validates a loan account type and requests a new customer subaccount from the banking account service. It is a state-changing function, despite returning a scalar number.

##### 1. Validate account type against balance classification

Select exactly one LOAN_ACC_TYPES_PR row matching P_LOAN_ACC_TYPE and either ACC_BALANCE_TYPE = ALL or the classification derived from the first character of P_BALANCE_ACC. A leading 9 maps to OFF; any other value (including a NULL first character) maps to ON. This is the source's classification rule, not a general GL numbering standard.

For example, a configured OFF type can pass for a balance account starting with 9; it cannot pass for one starting with 1 unless the configuration instead allows ALL. Lookup failure invokes R with message GNI_SYSTEM_DUZGUN_DEYIL and the account type/balance account.

##### 2. Duplicate loan account prevention

Read CS_ACCOUNT for the same P_LOAN_DOC_NO and resolved ACC_TYPE. For each matching row invoke R with GNI_SYSTEM_OPEN_NEW_ACC. No branch, customer, currency, tranche or closed-account filter is applied; an existing closed account of the same type also matches. This is a precreation check, not an explicit locking or uniqueness guarantee under concurrent requests.

##### 3. Delegate creation

Call GLBL_HESAP.YENI_M2_HESAPNO with the following mappings:

| Input | Account-service argument |
|---|---|
| P_BRANCH_NO | SUBEKOD |
| P_CUSTOMER_NO | MUSTERINO |
| P_BALANCE_ACC | HESAPTURUNO |
| P_DETAIL_CODE | DETAYKOD |
| P_CCY_ID | DOVIZKOD |
| P_MAIN_ACC | ANAEKNO |
| P_CR_INT_RATE | A_FORAN |
| P_DR_INT_RATE | B_FORAN |
| P_COM_INT_RATE | K_FORAN |
| P_PRODUCT_CODE | PRODUCT_KOD |
| P_PERIOD_ID | PERIOD_ID |
| P_LOAN_DOC_NO | P_LOAN_DOC_NO |
| Resolved account type | P_ACC_TYPE |
| P_TX_FID | P_TX_FID |

P_ACC_DESCRIPTION is used in the exception message only; it is not forwarded as an account-creation argument. Return the number supplied by the service without a separate NULL or positivity check.

##### 4. Error handling and effects

Exceptions from the account service invoke R with GNI_SYSTEM_OPEN_NEW_ACC_BALANCE, description, GL balance account and SQLERRM. No explicit COMMIT, ROLLBACK or direct account INSERT occurs in this wrapper; actual account creation and its transaction behavior belong to the service. The function does not reuse an existing account identifier on duplicate detection.

**Source reference:** supplied Body lines 3854–3921; Specification lines 343–357.

**Signature**

```sql
function get_new_acc(p_branch_no       in number,
                       p_customer_no     in number,
                       p_balance_acc     in varchar2,
                       p_detail_code     in varchar2,
                       p_ccy_id          in number,
                       p_main_acc        in number default null,
                       p_cr_int_rate     in number default null,
                       p_dr_int_rate     in number default null,
                       p_com_int_rate    in number default null,
                       p_product_code    in number default null,
                       p_period_id       in number default null,
                       p_acc_description in varchar2,
                       p_loan_doc_no     in varchar2,
                       p_loan_acc_type   in varchar2,
                       p_tx_fid          in number) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_no` | IN | Branch identifier |
| `p_customer_no` | IN | Customer identifier |
| `p_balance_acc` | IN | GL balance account; first character determines ON/OFF compatibility |
| `p_detail_code` | IN | Optional-detail value forwarded as DETAYKOD (explicit argument required) |
| `p_ccy_id` | IN | Currency identifier forwarded to account service |
| `p_main_acc` | IN | Optional main-account subnumber linkage |
| `p_cr_int_rate` | IN | Credit interest rate |
| `p_dr_int_rate` | IN | Debit interest rate |
| `p_com_int_rate` | IN | Commission interest rate |
| `p_product_code` | IN | Product identifier/code passed as PRODUCT_KOD |
| `p_period_id` | IN | Accounting period classification |
| `p_acc_description` | IN | Description used in account-creation error message |
| `p_loan_doc_no` | IN | Loan document used in duplicate check and account linkage |
| `p_loan_acc_type` | IN | Configured loan account type validated before creation |
| `p_tx_fid` | IN | Transaction context passed to account service |

**Returns:** NUMBER new account identifier returned by GLBL_HESAP.YENI_M2_HESAPNO.

**Dependencies:** LOAN_ACC_TYPES_PR, CS_ACCOUNT, GNI_MESSAGE, GLBL_HESAP.YENI_M2_HESAPNO. See [Dependency register](dependencies.md).

**Errors:** Incompatible/missing account type, existing same-type account and service failures invoke R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="get-acc-type-by-status"></a>
#### get_acc_type_by_status

**Type:** Function

**Description**

Resolves the account-type representation of the same logical account category across two loan statuses. The mapping comes from configuration rather than a hardcoded status-transition rule.

##### 1. Mapping resolution

Join LOAN_ACC_TYPE_MAPPING twice, as source F and target T, using equality of MAP_ACC_TYPE. Select T.ACC_TYPE where F.ACC_TYPE equals P_ACC_TYPE, F.MAP_LOAN_STATUS equals P_FROM_LOAN_STATUS and T.MAP_LOAN_STATUS equals P_TO_LOAN_STATUS. All comparisons are exact; no normalization or fallback is applied. The default source status is NORM.

Exactly one mapping pair must match. Even a transition to the same status requires matching configuration. This is not a validator of whether a business status transition is permitted.

##### 2. Illustrative mapping

Assume the same MAP_ACC_TYPE has a NORM row with ACC_TYPE MAIN and a WOFF row with ACC_TYPE NPL_MAIN. Under that hypothetical configuration, GET_ACC_TYPE_BY_STATUS('MAIN','WOFF') returns NPL_MAIN. Reversing the source and target statuses with the appropriate source account type returns MAIN. The actual configured mapping rows determine all results.

##### 3. Cache, access and errors

The signature declares RESULT_CACHE. The query includes USE_NL and explicit INDEX hints for IDX_LOAN_ACC_TYPE_MAPPING on both aliases. Actual execution-plan selection and performance depend on the Oracle environment; no measured performance is claimed. NO_DATA_FOUND invokes a dedicated R message; duplicate rows and other failures invoke the generic mapping error with all three input values. No DML, COMMIT or ROLLBACK is performed.

**Source reference:** Body lines 6355–6386; Specification lines 387–390.

**Signature**

```sql
function get_acc_type_by_status(p_acc_type         varchar2,
                                  p_to_loan_status   varchar2,
                                  p_from_loan_status varchar2 default 'NORM')
    return varchar2 result_cache;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_acc_type` | IN | Existing account type in the source status |
| `p_to_loan_status` | IN | Target loan status used to select the corresponding mapped account type |
| `p_from_loan_status` | IN | Source loan status; defaults to NORM |

**Returns:** VARCHAR2 target ACC_TYPE from the matching mapping pair.

**Dependencies:** LOAN_ACC_TYPE_MAPPING; [get_plan_error](#get-plan-error). See [Dependency register](dependencies.md).

**Errors:** Missing mapping or other lookup failure invokes R; no fallback account type is returned explicitly. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounts-guarantees-and-closure)

---

<a id="domain-payments-and-balances"></a>
## Payments and balances

**Responsibility:** Allocates and evaluates loan payments, plan amounts, and outstanding amounts.

[↑ API Index](#api-index)

### Procedures

<a id="post-int-amount-to-plan"></a>
#### post_int_amount_to_plan

**Type:** Procedure

**Description**

Synchronizes a scheduled interest installment with the supplied accrual amount, accounting for payments already made and unpaid amounts on earlier open installments. It supports both ordinary and tranche schedules; it does not itself post a general-ledger journal.

##### 1. Account eligibility and principal mapping

The procedure first reads `LOAN_ACC_TYPES_PR` for the supplied account type. The row must have `HAS_PAYMENT_PLAN_YN = 'Y'` and belong to one of `INT, INT_TRS, OVD_INT, PEN`. However, the subsequent execution branch permits only account group `INT`; other groups are rejected even if they passed the initial lookup.

For the interest group, the corresponding principal account type is obtained through an explicit mapping: `INT → MAIN`, `NPL_INT → NPL_MAIN`. Other input values map to NULL. The routine looks for the matching principal installment on the requested date, using a UNION ALL of standard and tranche schedules; the tranche query additionally matches the tranche number. Exactly one row must be returned. No matching row or multiple matching rows invoke the principal-lookup error handler.

##### 2. Early exit for fully paid principal

The principal outstanding amount is calculated as NVL(PAYMENT_AMOUNT, 0) minus NVL(PAID_AMOUNT, 0). If its schedule update type is 3 and the outstanding amount is exactly zero, the procedure returns immediately. This occurs before the schedule selector is validated or logging begins.

##### 3. Schedule selection and logging

| Selector | Target | Log operation |
|---|---|---|
| N | LOAN_PAYMENT_PLAN | LOAN_API.TABLE_LOG_OPERATION, with literal table name LOAN_PAYMENT_LOAN |
| Y | LOAN_TRANCHE_PAYMENT_PLAN | LOAN_TRANCHE_API.TABLE_LOG_OPERATION, with table name LOAN_TRANCHE_PAYMENT_PLAN |
| Other / NULL | None | Application error |

Both log calls use the transaction identifier and LOGGING operation. The standard-plan literal LOAN_PAYMENT_LOAN is preserved here exactly as supplied; its mapping to the actual schedule requires review of the logging routine.

##### 4. Installment calculation

For a non-grace installment, the updated scheduled amount equals:

`New payment amount = supplied amount + already paid amount - sum of outstanding earlier open installments`

The earlier installments must belong to the same loan and account type, precede the target date and have IS_CLOSED = 'N'. In the tranche branch, they must also belong to the same tranche. The sum uses PAYMENT_AMOUNT minus NVL(PAID_AMOUNT, 0), with a zero fallback when the aggregate is NULL.

For example, if the supplied amount is 150, the current installment has 20 already paid and earlier open installments have 40 outstanding, the new scheduled amount is 130; the remaining amount on that installment is 110. This is an illustrative calculation, not a production test.

For a grace-payment interest row (IS_GRACE_PAYMENT = 'Y'), the existing PAYMENT_AMOUNT is retained. Both paths set IS_CLOSED = 'N'. The procedure updates existing rows only; it does not insert missing installments or clamp negative calculated values.

##### 5. Validation and transaction effects

A zero-row update invokes R with a missing-plan message. The account configuration lookup and principal lookup also invoke R on failure. No explicit COMMIT or ROLLBACK is present in this method; transaction effects of called logging routines and the R helper require separate verification. The caller must manage the transaction according to the surrounding operation.

**Source reference:** supplied LOAN_API Body, lines 35–177; Specification, lines 74–80.

**Signature**

```sql
procedure post_int_amount_to_plan(p_doc_no               in varchar2,
                                    p_tranche_no           in number,
                                    p_tx_fid               in number,
                                    p_acc_type             in varchar2,
                                    p_amount               in number,
                                    p_plan_date            in date,
                                    p_with_tranche_info_yn in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_tranche_no` | IN | Tranche identifier |
| `p_tx_fid` | IN | Transaction identifier |
| `p_acc_type` | IN | Loan account type |
| `p_amount` | IN | Amount supplied for processing |
| `p_plan_date` | IN | Target installment date |
| `p_with_tranche_info_yn` | IN | Y selects tranche schedule; N selects standard schedule |

**Dependencies:** `LOAN_TRANCHE_API` · [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="generate-allocated-payment-list"></a>
#### generate_allocated_payment_list

**Type:** Procedure

**Description**

Builds an ordered collection of eligible loan accounts and allocates a requested payment in up to two passes. It returns both account-level payment amounts and an indicator of whether principal payments exceed the due principal schedule. This procedure prepares allocation data; it does not debit the payment account or execute a journal.

##### 1. Requested amount and eligible account selection

Initialize the working requested amount to NVL(P_PYM_AMOUNT,0), the output collection to empty and the schedule-update flag to N. A negative amount invokes R; zero is accepted for debt-information retrieval.

Join CS_ACCOUNT to KRD_TEKLIF_DETAY and KRD_TESIS by loan document, and outer-join LOAN_ACC_TYPES_PR and KRD_PYM_ORDER by account type, with payment-order TYPE_ID matching the contract PYM_ORDER_TYPE. A candidate must belong to P_DOC_NO, have a nonzero absolute account balance, have P_OPER_TYPE present in IN_LIST(ALLOCATION_OPER_TYPE), and have NVL(ALLOCATION_TYPE,'X') different from NONE.

Calculate the balance as ABS(NVL(DAILY_CREDIT,0) - NVL(DAILY_DEBIT,0) + NVL(CREDIT,0) - NVL(DEBIT,0)). Sort by KRD_PYM_ORDER.ORDER_NO; no tie-breaker is specified. IS_PAYABLE is used in the projected account-type validation, rather than as an unconditional selection filter: for payable/default-payable rows a missing account-type or order configuration yields a NULL projected type and invokes R.

##### 2. Resolve payment-account routing

When IS_PARTNER_PYMT_YN = Y, take payment branch, customer and subaccount from KRD_TESIS.PARTNER_BRANCH_NO, PARTNER_CUSTOMER_NO and PARTNER_PAYMENT_ACC. Otherwise use ODENIS_SUBE_KOD, ODENIS_MUSTERI_NO and ODENIS_HESAP_NO. All three resolved values must be non-NULL.

Create an account record with its identity, current balance, allocation type and routing information; initialize PLAN_AMOUNT to NULL and PYMT_AMOUNT to zero. Although HAS_PAYMENT_PLAN_YN is selected in the cursor, the record constructor does not explicitly assign WITH_PAYMENT_PLAN or TRANCHE_NO. The standard allocation routine is distinct from the tranche allocator.

##### 3. Two-pass allocation algorithm

For each pass, process all collection elements in the configured order.

| Pass | BY_SCHEDULE account capacity | Other account capacity |
|---|---|---|
| 1 | GET_PLAN_PAYMENT_AMOUNT(document, account type), using its default logical date; also populate PLAN_AMOUNT | Account balance minus amount already assigned |
| 2 | Account balance minus amount already assigned | Account balance minus amount already assigned |

For a positive capacity B, set the candidate assignment to the lesser of the current remaining request R and B. The implementation then subtracts B (not the assignment) from R. Add the assignment to the account record only when it is positive. This can leave R negative after the request is exhausted; later nonpositive assignments are ignored. The outer pass loop exits after the current pass when R <= 0.

The first pass is not exclusively schedule-based: non-BY_SCHEDULE types can receive their full outstanding balance in payment-priority order. A zero request still traverses the first pass and can populate schedule information without positive allocations.

##### 4. Allocation validation and plan-update indicator

After each positive assignment, reject a cumulative payment on that record greater than its account balance. For account type MAIN or NPL_MAIN, compare its cumulative allocated amount to GET_PLAN_PAYMENT_AMOUNT; when strictly greater, set the flag to Y. Equality does not require a schedule update through this test. The flag is not reset to N later in the loop.

There is no final assertion that the full requested amount has been allocated and no OUT parameter for the unallocated remainder. In particular, a request larger than all available balances can return a partial allocation rather than raise solely because a remainder exists. Downstream validation must handle that situation. This distinction is important when a caller passes the original requested amount along with the generated list.

##### 5. Illustrative payment allocation

Assume priority order INT then MAIN, both BY_SCHEDULE, with interest balance/due of 30 and principal balance 500/due 100.

| Requested amount | INT allocated | MAIN allocated | Schedule-update flag |
|---:|---:|---:|---|
| 80 | 30 | 50 | N |
| 130 | 30 | 100 | N |
| 200 | 30 | 170 | Y |

For 200, pass 1 assigns 130 in total and pass 2 assigns the remaining 70 to principal. A request of 600 can allocate at most 530 under these assumptions; this procedure does not explicitly reject the remaining 70 at exit. These examples assume valid unique account configuration and no concurrent balance changes.

##### 6. Return and side effects

Return the entire constructed collection, including eligible records with zero payments, through P_PAYMENT_LIST and the Y/N indicator through P_HAS_SCHEDULE_UPD_TYPE. No direct DML, journal posting, COMMIT or ROLLBACK occurs. No local exception handler is present. See [add_payment_details](#add-payment-details) for enrichment of explicitly supplied amounts and [do_Auto_Payment](#do-auto-payment) for the execution workflow.

**Source reference:** Body lines 6388–6536; Specification lines 392–396.

**Signature**

```sql
procedure generate_allocated_payment_list(p_doc_no                in varchar2,
                                            p_oper_type             in varchar2,
                                            p_pym_amount            in number,
                                            p_has_schedule_upd_type out varchar2,
                                            p_payment_list          out loan_api.g_loan_accounts_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_oper_type` | IN | Operation code used to filter configured ALLOCATION_OPER_TYPE lists |
| `p_pym_amount` | IN | Requested payment; NULL is treated as zero; negative amounts rejected |
| `p_has_schedule_upd_type` | OUT | Y if a positive MAIN/NPL_MAIN allocation exceeds its due plan amount; otherwise N |
| `p_payment_list` | OUT | Ordered account collection including balances, allocation amounts and payment-account routing |

**Dependencies:** CS_ACCOUNT, LOAN_ACC_TYPES_PR, KRD_PYM_ORDER, KRD_TEKLIF_DETAY, KRD_TESIS, IN_LIST; [get_plan_payment_amount](#get-plan-payment-amount). See [Dependency register](dependencies.md).

**Errors:** Missing required configuration or payment-account coordinates, negative request or per-record payment greater than balance invokes R; no final full-allocation check. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="add-payment-details"></a>
#### add_payment_details

**Type:** Procedure

**Description**

Enriches and validates an explicitly supplied collection of loan-account payments. Unlike GENERATE_ALLOCATED_PAYMENT_LIST, it preserves the caller's requested per-row payment amounts rather than distributing a total according to payment priority.

##### 1. Resolve each requested account

Iterate the supplied P_PAYMENT_LIST from 1 to COUNT when it is nonempty. For each element, select exactly one matching CS_ACCOUNT row by P_DOC_NO and the element's ACC_TYPE, joined to the contract and facility by document. Outer-join KRD_PYM_ORDER by ACC_TYPE and the contract's PYM_ORDER_TYPE. The query does not use the input branch/customer/subaccount or tranche number to distinguish the loan account. A missing, duplicate or otherwise failed lookup invokes R with the account type, requested amount and SQLERRM.

Refresh the loan account's branch, customer, subaccount, absolute net balance, allocation type and partner indicator. Compute PLAN_AMOUNT with GET_PLAN_PAYMENT_AMOUNT using the document and account type (default date). Preserve the input payment amount through NVL(amount,0), and carry its TRANCHE_NO and WITH_PAYMENT_PLAN fields into the output record. These preserved fields do not change the standard account or plan lookup predicates.

##### 2. Resolve the source payment account

For IS_PARTNER_PYMT_YN = Y use the facility's partner payment branch/customer/subaccount, overriding any caller-supplied coordinates. Otherwise prefer each non-NULL input payment coordinate individually, falling back to the corresponding facility ODENIS_* field. The resulting three coordinates must all be non-NULL. This routine checks their presence, not the source account's available balance or the existence of the combined coordinate tuple.

##### 3. Validate and determine plan-update requirement

Apply the following checks in order:

| Condition | Action |
|---|---|
| ALLOCATION_TYPE is NULL | Invoke R; payment-order parameter absent |
| PYMT_AMOUNT <= 0 | Invoke R; zero or negative payment |
| PYMT_AMOUNT > BALANCE | Invoke R; exceeds current account balance |
| Any payment coordinate is NULL | Invoke R; incomplete payment routing |
| MAIN/NPL_MAIN and PYMT_AMOUNT > PLAN_AMOUNT | Set schedule-update flag Y |

The method checks each input element independently; it does not combine duplicate account types or validate the sum of duplicate requested amounts against a single account balance. It has no operation-type input and does not apply the allocation-operation filter used by the generator. A non-NULL allocation type NONE is not explicitly rejected here.

For example, a MAIN payment of 120 against balance 500 and due plan amount 100 passes these amount checks and sets Y. A payment of 501 fails the balance check; a payment of 100 leaves N if no other row requires an update.

##### 4. Rebuild the output collection

Append each enriched record to a new collection in the input order. At normal completion, replace P_PAYMENT_LIST with the rebuilt collection and return the schedule-update flag, initially N. An initialized empty input produces an empty output and N. An atomically NULL collection is not explicitly initialized before its COUNT access. No additional allocation, rounding, direct DML, COMMIT or ROLLBACK occurs.

**Source reference:** Body lines 6538–6642; Specification lines 398–400.

**Signature**

```sql
procedure add_payment_details(p_doc_no                in varchar2,
                                p_has_schedule_upd_type out varchar2,
                                p_payment_list          in out loan_api.g_loan_accounts_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_has_schedule_upd_type` | OUT | Y if any validated MAIN/NPL_MAIN payment exceeds its due plan amount; otherwise N |
| `p_payment_list` | IN OUT | Input explicit account payments; replaced by enriched, validated records in the original order |

**Dependencies:** CS_ACCOUNT, KRD_PYM_ORDER, KRD_TEKLIF_DETAY, KRD_TESIS; [get_plan_payment_amount](#get-plan-payment-amount), [generate_allocated_payment_list](#generate-allocated-payment-list). See [Dependency register](dependencies.md).

**Errors:** Account lookup failure, missing allocation type, nonpositive/excessive payment or incomplete payment-account coordinates invokes R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="do-auto-payment"></a>
#### do_Auto_Payment

**Type:** Procedure

**Description**

Executes automatic loan collections using the logical business date, configured payment operations and payment-account balances. It coordinates candidate prioritization, allocation, KRD2204 operation preparation, plan updating, validation, execution and batch-error handling for ordinary and tranche-based loans.

##### 1. Processing date, operation families and batch scope

Capture GLBL.GETSYSDATE once in L_SYSDATE. Iterate the operation values returned by IN_LIST('LP_PAYMENT,PAYMENT'). For each outer operation, call GNI_UTILITY.DELETE_BATCH_ERROR with the logical date, outer operation code, P_MIN_ID as branch and NULL object ID. The error-deletion call is not scoped to P_DOC_NO even when an individual document is supplied.

Within each operation family, perform passes I = 1 and 2 unless restricted by P_TEST_PARAM:

| Test parameter | Passes |
|---|---|
| NULL | Both |
| 1 | First only |
| 2 | Second only |
| Other value | Neither |

The final batch-error check still runs for the outer operation even if neither pass is executed. P_TEST_PARAM selects passes; it is not a dry-run flag, and selected passes perform real operations.

##### 2. Contract and payment-account eligibility

Join KRD_TEKLIF_DETAY to KRD_TESIS by SENED_NO and to the payment-account CS_ACCOUNT row using the facility's ODENIS_SUBE_KOD, ODENIS_MUSTERI_NO and ODENIS_HESAP_NO. Require:

- Contract KDATE IS NULL; automatic-payment flag NVL(OTOMATIK_EH,'H') = E.
- LOAN_STATUS differs from LEGAL_PROC; product URUN_KOD not in (50001).
- AUTO_PAYMENT_TYPE >= current pass number.
- No EOD_PROGRAMS_EXCEPTION for the contract branch, customer and main account with NVL(OPER_TABLE,'LA') = LA.
- A non-NULL facility payment subaccount, branch between NVL(P_MIN_ID,0) and NVL(P_MAX_ID,999999), and document matching NVL(P_DOC_NO,SENED_NO).
- Positive absolute net payment-account balance, including daily movements, and INSTR(UPPER(ACCOUNT_FEATURE),'NB') = 0.

The account-selection test uses the absolute balance, not the later REAL_BALANCE result. There is no explicit payment-account closure predicate. NULL product, status or account feature values can fail the corresponding SQL predicates. Eligibility is evaluated again for each pass by its own cursor.

##### 3. Resolve the operation code and debt target

When the outer operation is PAYMENT, map WOFF loans to WOFF_PAYMENT and all other selected statuses to PAYMENT. For LP_PAYMENT, retain LP_PAYMENT.

GET_LOAN_AMOUNT receives the selected document, logical date, resolved operation code and the following mode:

| Pass | Configured AUTO_PAYMENT_TYPE | Amount mode | Purpose |
|---|---|---|---|
| 1 | 1 or 2 | DUE | Scheduled/collectible amount |
| 2 | 2 | DEBT | Outstanding eligible debt for off-plan collection |

The cursor actually permits any AUTO_PAYMENT_TYPE >= pass number; the table describes the supported normal configurations. For type 2 in pass 2, separately calculate DUE without an operation filter for sorting. Only records with the operation-filtered PLAN_AMOUNT > 0 continue.

##### 4. Payment prioritization

Calculate overdue days as the greater of NVL(logical date - GET_OVD_DATE(document,'OVD_MAIN',logical date),0) and the corresponding OVD_INT expression. Obtain NEXT_PLAN_DATE as MIN(PLAN_DATE) on or after the logical date from the standard LOAN_PAYMENT_PLAN, without account-type or closed-row restriction.

Order candidates by:
1. Overdue days descending.
2. NVL(DUE_PLAN_AMOUNT,PLAN_AMOUNT) descending.
3. NEXT_PLAN_DATE ascending.

This prioritizes overdue duration first, then the selected debt measure, then the next schedule date. There is no additional document tie-breaker. The next-date query is also used for tranche candidates; it does not read the tranche schedule directly.

##### 5. Recheck funds and calculate requested payment

Before processing each selected loan, clear the local tranche collection, initialize a fresh loan-account collection and reset the schedule-update flag. Refresh the facility payment account through GLBL_BAKIYE.REAL_BALANCE. This is necessary because multiple loans may share the same payment account and earlier collections may change its available funds.

For the outer LP_PAYMENT operation, multiply the returned available amount by GLBL_CCY.GET_CUR_RATE using the contract currency ID. The procedure does not explicitly round that conversion here. No such multiplication occurs in the PAYMENT family.

For AUTO_PAYMENT_TYPE = 1 or any first-pass candidate, requested amount = LEAST(NVL(PLAN_AMOUNT,0),NVL(available balance,0)). For type 2 in pass 2, requested amount = NVL(available balance,0). Otherwise invoke R for an invalid automatic-payment type. Note that pass 1 enters the first branch regardless of a higher type value.

Pass 2 does not cap the requested amount at the calculated DEBT amount. The allocation result and downstream KRD2204 validation must be distinguished from this requested amount. Only a strictly positive request enters transaction creation; zero and negative values skip it.

##### 6. Allocate by standard or tranche processing

Obtain a transaction FID through TRN_BROKER.GET_ID. For WITH_TRANCHE_INFO_YN = Y, invoke LOAN_TRANCHE_API.DO_TRANCHE_OPERATION with PROCESS = ALLOCATE, the resolved operation, transaction/document, requested amount, configured schedule-update type and NULL tranche selector. Receive the allocation collection, tranche collection and schedule-update flag.

Otherwise invoke GENERATE_ALLOCATED_PAYMENT_LIST with the document, operation and requested amount. That routine allocates by configured order in up to two passes and returns account records and a schedule-update indicator; it does not itself post accounting entries.

Illustration: a type-2 loan with 130 due and 530 total eligible debt, against available funds of 200, can request 130 in pass 1. If 70 remains when its payment account is refreshed in pass 2, it requests another 70. Actual allocation and posting depend on configuration and validation. These are illustrative figures, not an executed EOD test.

##### 7. Create the KRD2204 operation header

Call APEX_KRD2204_0_API_P.INS_KRD2204_0 using the transaction FID, operation code, document and memorandum, allocation type 1, requested amount, commission amount 0, state I and IS_EOD_TRN = Y. Pass HAS_SCHEDULE_UPD_TYPE as returned by the allocator, and use the loan's SCHEDULE_UPDATE_TYPE only when the flag equals Y; otherwise pass 0.

Read the generated header FID from APEX_KRD2204_0_COLL_P.G_NEW_FID. This parent FID connects the following account and tranche detail records to the same operation.

##### 8. Persist account and tranche allocation details

For each element of the returned account collection, call APEX_KRD2204_2_API_P.INS_KRD2204_2 with the header FID, transaction, document, state I, account type, loan-account branch/customer/subaccount, balance, allocated amount, payment-account coordinates, plan amount and tranche number. The loop does not explicitly omit records whose allocation equals zero.

When the tranche flag is Y and the tranche collection is non-NULL, insert each tranche detail using APEX_KRD2204_7_API_P.INS_KRD2204_7, passing its tranche number, transaction amount and schedule-update indicator along with the shared header and transaction context.

##### 9. Update plan and execute the transaction

Set KRD2204_0_API.G_CALLER = SS, G_TXFID to the transaction FID and G_FID to the generated header FID.

For WITH_TRANCHE_INFO_YN = N, explicitly call KRD2204_0_API.UPDATE_PAYMENT_PLAN with the operation, document, requested amount and schedule-update mode selected from the returned flag. The allocation branch treats any value other than Y as standard, but this explicit plan-update branch requires exactly N.

Next call KRD2204_0_API.JUSTDOIT(transaction FID,'VALIDATE'), then JUSTDOIT again with the FID and additional-information collection containing EOD_SOD = P_EOD_SOD. The procedure does not independently validate P_EOD_SOD or use it to choose a separate candidate date or pass. It forwards that marker to the execution workflow; detailed journal and plan effects belong to KRD2204 and the tranche package.

##### 10. Commit, rollback and batch error lifecycle

The per-candidate block executes COMMIT after the positive-payment branch, including candidates whose refreshed funds cause payment to be skipped. On WHEN OTHERS, execute ROLLBACK and call GNI_UTILITY.LOG_BATCH_ERROR with local transaction FID, logical date, outer operation code, P_MIN_ID, document and SQLERRM. The local transaction FID is assigned only on a positive request and is not explicitly reset at the start of each candidate; an early exception may therefore be logged with NULL or a previous FID.

If the error logger returns normally, iteration can continue. Candidate-query evaluation and outer setup/check calls are outside the per-candidate exception block. At the end of both passes for each outer operation, call GNI_UTILITY.HAS_BATCH_ERROR with the logical date, outer operation, P_MIN_ID and P_DOC_NO. Its exact reporting or raising behavior depends on the external utility. Previously committed candidates are not rolled back by a later candidate's failure.

##### 11. Execution summary and limitations

The normal sequence is operation-family setup → due pass → optional debt pass → select/prioritize loan → refresh available funds → allocate → create KRD2204 header/details → update standard plan when applicable → validate → execute → commit, with per-candidate rollback/logging on exception and final batch-error checking per operation.

The supplied implementation establishes orchestration, selection and transaction boundaries but does not prove that every delegated payment amount is posted successfully or that an over-request is accepted. Runtime tests require actual loan, account, allocation and KRD2204 configurations. No external service implementation or production result is inferred.

**Source reference:** supplied LOAN_API Body lines 6644–6929; Specification lines 402–412.

**Signature**

```sql
Procedure do_Auto_Payment(p_min_id     number default null,
                            p_max_id     number default null,
                            p_doc_no     in varchar2 default null,
                            p_eod_sod    in varchar2 default 'E',
                            p_test_param in number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch filter; NULL defaults to 0 in candidate selection; also passed as batch-error branch |
| `p_max_id` | IN | Inclusive upper branch filter; NULL defaults to 999999 |
| `p_doc_no` | IN | Optional loan document restricting candidate selection and final error check |
| `p_eod_sod` | IN | Processing marker (normally E or S), forwarded as additional history information; logical date is GLBL.GETSYSDATE |
| `p_test_param` | IN | NULL runs both passes; 1/2 selects one pass; other values skip both; not dry-run |

**Dependencies:** KRD_TEKLIF_DETAY, KRD_TESIS, CS_ACCOUNT, EOD_PROGRAMS_EXCEPTION, LOAN_PAYMENT_PLAN, GNI_UTILITY, GLBL_BAKIYE, GLBL_CCY, TRN_BROKER, LOAN_TRANCHE_API, APEX_KRD2204_0_API_P, APEX_KRD2204_0_COLL_P, APEX_KRD2204_2_API_P, APEX_KRD2204_7_API_P, KRD2204_0_API; [get_loan_amount](#get-loan-amount), [get_ovd_date](#get-ovd-date), [generate_allocated_payment_list](#generate-allocated-payment-list). See [Dependency register](dependencies.md).

**Errors:** Invalid payment-type branch invokes R; candidate exceptions trigger rollback and batch-error logging. Outer utility and cursor errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

### Functions

<a id="get-overdue-min-amount"></a>
#### get_overdue_min_amount

**Type:** Function

**Description**

Resolves the product-level minimum overdue amount used by downstream delinquency decisions. It reads a single product configuration row from PKRD_TURKOD_PR using URUN_KOD = P_PRODUCT_CODE.

##### 1. Principal and interest mapping

| P_ACC_TYPE | Configuration column |
|---|---|
| MAIN | OVERDUE_MIN_AMOUNT_MAIN |
| INT | OVERDUE_MIN_AMOUNT_INT |
| Other or NULL | NULL |

The DECODE comparison does not uppercase the selector. NVL converts the selected NULL value to zero. For example, a product with principal threshold 20 and interest threshold 5 returns 20 for MAIN and 5 for INT. A selector such as OVD_MAIN or lowercase main returns zero rather than triggering an account-type error.

##### 2. Scope and error behavior

This is a product-level lookup only: it does not read contract-level overrides, apply a grace period, calculate overdue balances or enforce a nonnegative threshold. NO_DATA_FOUND invokes a specific product-not-found message through R; duplicate product rows and other lookup failures invoke a general product lookup error. Neither exception handler has an explicit return. There is no DML or transaction control.

**Source reference:** supplied LOAN_API Body, lines 2253–2274; Specification, lines 176–177.

**Signature**

```sql
function get_overdue_min_amount(p_product_code in number,
                                  p_acc_type     in varchar2) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_product_code` | IN | Loan product code matched against PKRD_TURKOD_PR.URUN_KOD |
| `p_acc_type` | IN | Exact MAIN or INT selector; other values resolve to zero |

**Returns:** Configured minimum overdue amount, with NULL mapped to zero.

**Dependencies:** PKRD_TURKOD_PR.

**Errors:** Missing product or other lookup failures invoke R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="get-overdue-grace-days"></a>
#### get_overdue_grace_days

**Type:** Function

**Description**

Resolves the product-level overdue grace-day configuration for principal or interest. It reads PKRD_TURKOD_PR using the supplied product code and requires exactly one matching row.

##### 1. Selector and result

| P_ACC_TYPE | Configuration column |
|---|---|
| MAIN | OVERDUE_GRACE_DAYS_MAIN |
| INT | OVERDUE_GRACE_DAYS_INT |
| Other or NULL | NULL |

The exact DECODE selector is case-sensitive in the ordinary binary-comparison context. The returned value is NVL(configured value,0). For a product configured with 3 principal grace days and 5 interest grace days, MAIN returns 3 and INT returns 5. The function neither determines working-day versus calendar-day treatment nor adds the grace days to a date. It does not read loan-specific overrides or validate the returned value's sign or integrality.

##### 2. Errors and side effects

Missing product configuration is reported through a dedicated R message; all other lookup errors, including duplicate matches, use the general product lookup message. An unsupported selector is not an error if the product exists; it produces zero. No direct DML, COMMIT or ROLLBACK occurs.

**Source reference:** supplied LOAN_API Body, lines 2276–2297; Specification, lines 179–180.

**Signature**

```sql
function get_overdue_grace_days(p_product_code in number,
                                  p_acc_type     in varchar2) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_product_code` | IN | Loan product code matched against PKRD_TURKOD_PR.URUN_KOD |
| `p_acc_type` | IN | Exact MAIN or INT selector; other values resolve to zero |

**Returns:** Configured product-level grace-day count; NULL becomes zero.

**Dependencies:** PKRD_TURKOD_PR.

**Errors:** Missing product or other lookup failures invoke R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="get-next-plan-pym"></a>
#### get_next_Plan_Pym

**Type:** Function

**Description**

Returns a nonnegative aggregate of open scheduled amounts through the next plan date on or after the supplied reference date. It reads the standard payment-plan table; it does not collect a payment.

##### 1. Determine the next-date boundary

Find MIN(PLAN_DATE) from LOAN_PAYMENT_PLAN for the requested document with PLAN_DATE >= P_DATE. The boundary query does not filter account type, closed status or outstanding amount. If no future or same-date row exists, the boundary is NULL and the outer date comparison does not select rows.

##### 2. Aggregate selection

The outer query requires the requested DOC_NO, IS_CLOSED = 'N', HAS_PAYMENT_PLAN_YN = 'Y' in LOAN_ACC_TYPES_PR, and either the exact account type or the literal ALL selector. It includes all qualifying rows whose plan date is on or before the next-date boundary, not solely rows on the boundary date.

The supplied body joins the two tables using A.DOC_NO = P.ACC_TYPE, rather than A.ACC_TYPE = P.ACC_TYPE. This literal predicate is important: the intended account-configuration join cannot be substituted when describing actual behavior. A normal document without a matching account-type configuration value under this predicate may return zero. This is a static source observation, not a tested production defect.

##### 3. Amount and illustrative behavior

Sum NVL(PAYMENT_AMOUNT,0) - NVL(PAID_AMOUNT,0) across qualifying rows, default an empty aggregate to zero, and return GREATEST(0,total). Assuming rows satisfy all actual predicates, outstanding amounts of 40 on an earlier date and 100 at the next date contribute 140. A later installment is excluded. Negative net totals are clamped to zero; individual rows are not independently clamped.

##### 4. Effects

No tranche dispatch, direct DML, COMMIT, ROLLBACK or local exception handler. Compare [get_plan_payment_amount](#get-plan-payment-amount), which uses an explicit cutoff date, a different configuration join and a tranche-aware branch.

**Source reference:** supplied LOAN_API Body, lines 3086–3106; Specification, lines 240–242.

**Signature**

```sql
Function get_next_Plan_Pym(p_doc_no   In Varchar2,
                             P_date     In Date,
                             p_acc_type in varchar2) Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `P_date` | IN | Reference date used to select the next plan-date boundary |
| `p_acc_type` | IN | Exact account type or ALL for unrestricted account-type selection |

**Returns:** NUMBER nonnegative net outstanding sum through the next plan-date boundary.

**Dependencies:** LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR. See [Dependency register](dependencies.md).

**Errors:** No explicit business exception; SQL errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="get-plan-payment-amount"></a>
#### get_plan_payment_amount

**Type:** Function

**Description**

Returns outstanding scheduled amounts through the requested date, dispatching to a tranche-aware implementation when the loan configuration requires it. It measures scheduled debt, not necessarily the current accounting balance.

##### 1. Resolve the schedule type

Select WITH_TRANCHE_INFO_YN from KRD_TEKLIF_DETAY where SENED_NO equals P_DOC_NO. The lookup requires exactly one loan row. When the flag is exactly Y, immediately return LOAN_TRANCHE_API.GET_PLAN_PAYMENT_AMOUNT with the same document, date and account type and P_TRANCHE_NO = NULL. The exact interpretation of a NULL tranche selector and any return clamp in that branch belong to the delegated implementation, not this wrapper.

##### 2. Standard loan selection

For all other flag values, including NULL, join LOAN_PAYMENT_PLAN to LOAN_ACC_TYPES_PR by ACC_TYPE. Select rows matching the loan document, configured HAS_PAYMENT_PLAN_YN = 'Y', IS_CLOSED = 'N' and PLAN_DATE <= P_DATE. P_ACC_TYPE is optional: the predicate A.ACC_TYPE = NVL(P_ACC_TYPE,A.ACC_TYPE) restricts to the supplied exact account type, or permits all matching types when NULL. The literal ALL is not a wildcard here.

No explicit restriction to non-grace or positive installment rows is applied.

##### 3. Outstanding balance calculation

Sum NVL(PAYMENT_AMOUNT,0) minus NVL(PAID_AMOUNT,0). Default the aggregate to zero, then return GREATEST(0,total). For example, two selected installments of 150 with 50 paid and 200 with 40 paid yield 260. An installment dated after P_DATE or marked closed contributes nothing. The nonnegative clamp is applied after aggregation; negative row amounts can offset positive ones.

##### 4. Relationship to other methods and errors

GET_LOAN_AMOUNT uses this method for BY_SCHEDULE accounts in DUE mode. Unlike GET_NEXT_PLAN_PYM, the cutoff is the exact supplied date rather than a date derived from the next installment. No local exception handler or explicit transaction control is present. A missing or duplicate loan row raises the SELECT INTO exception rather than returning zero; an existing standard loan with no matching eligible installments returns zero.

**Source reference:** supplied LOAN_API Body, lines 3142–3173; Specification, lines 249–252.

**Signature**

```sql
function get_plan_payment_amount(p_doc_no   in varchar2,
                                   p_date     in date default glbl.getsysdate,
                                   p_acc_type in varchar2 default null)
    return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_date` | IN | Inclusive plan-date cutoff; defaults to logical business date |
| `p_acc_type` | IN | Optional exact account type; NULL permits all matching types in standard branch |

**Returns:** NUMBER outstanding standard-plan aggregate clamped at zero, or the delegated tranche result.

**Dependencies:** KRD_TEKLIF_DETAY, LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, LOAN_TRANCHE_API.GET_PLAN_PAYMENT_AMOUNT; [get_loan_amount](#get-loan-amount). See [Dependency register](dependencies.md).

**Errors:** No local exception handler; loan lookup or tranche/SQL errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payments-and-balances)

---

<a id="domain-payment-schedules-and-dates"></a>
## Payment schedules and dates

**Responsibility:** Produces and adjusts repayment schedules, installment dates, and grace-period information.

[↑ API Index](#api-index)

### Procedures

<a id="recalculate-int-payment-plan"></a>
#### recalculate_int_payment_plan

**Type:** Procedure

**Description**

Recalculates future standard loan interest installments against a supplied remaining principal amount and interest rate. It also updates remaining principal and schedule-update indicators. The code uses fixed MAIN and INT account types, not the account type parameter as a selection criterion.

##### 1. Preconditions and principal schedule selection

The supported schedule-update modes are 3 and 4. The validation condition also includes LENGTH(P_ACC_TYPE) = -1, which cannot be true for an ordinary VARCHAR2 length. The NOT IN check does not explicitly reject NULL mode. No positive-principal, rate or convention validation is performed locally.

Read future MAIN rows of LOAN_PAYMENT_PLAN for the document where PLAN_DATE > GLBL.GETSYSDATE and SCHE_UPD_TYPE is in 0,1,2,3,4. There is no IS_CLOSED or grace-payment filter. Order by PLAN_DATE and derive the preceding selected date through LAG, defaulting to the logical business date. Outstanding principal per row is NVL(PAYMENT_AMOUNT,0) - NVL(PAID_AMOUNT,0). The initial working principal is P_MAIN_AMOUNT.

##### 2. Calculate period interest

For each selected principal installment, calculate:

`Interest = ROUND(remaining principal × (P_INT_RATIO / 100) × day-count fraction, 2)`

Use GLBL_FAIZ.DAY_COUNT_BASIS_NEW with the previous selected date, current plan date and P_INT_CALC_TYPE. The remaining principal is reduced only after calculating the period's interest.

##### 3. Schedule-update modes

| Mode | Zero outstanding principal installment | Nonzero outstanding principal installment |
|---|---|---|
| 3 | Add period interest to carry accumulator; set installment interest to zero | Add accumulated interest to current period amount; reset accumulator |
| 4 | Use calculated period interest directly | Use calculated period interest directly |

Mode 3 bases this behavior on outstanding principal equal to zero, not IS_GRACE_PAYMENT. If the final selected row is zero and no later nonzero row exists, the accumulated amount is not separately settled at loop exit.

Illustration: assume initial principal 1,000, annual rate 12%, day-count fraction 1/12 each period and outstanding principal installments 0, 400, 600. Calculated period interest before mode adjustment is 10, 10, 6. Mode 3 schedules 0, 20, 6; mode 4 schedules 10, 10, 6. Remaining principal after each period is 1,000, 600, 0. These are hypothetical inputs, not runtime test results.

##### 4. Update the existing schedule

Subtract the outstanding principal installment from the working remaining principal without clamping. Update every INT row matching document/date with new PAYMENT_AMOUNT, IS_CLOSED = N, PAID_AMOUNT = 0, REMAIN_AMOUNT = updated principal and SCHE_UPD_TYPE = requested mode. This can reset an existing paid amount on a future interest row.

Then update the selected MAIN row by FID with REMAIN_AMOUNT and SCHE_UPD_TYPE only. No new rows are inserted when an INT installment is missing, no row-count check is made, and P_ACC_TYPE does not alter either target type. Multiple matching INT rows on the same date receive the same amount.

##### 5. Transaction control and scope

Direct UPDATE operations are performed without explicit snapshot logging, COMMIT, ROLLBACK, or exception handling in this method. It neither recalculates the principal payment amounts nor posts journals. The caller must supply a consistent remaining principal and handle any necessary history and transaction boundaries.

**Source reference:** supplied Body lines 5181–5238; Specification lines 335–340.

**Signature**

```sql
procedure recalculate_int_payment_plan(p_doc_no               in varchar2,
                                         p_acc_type             in varchar2,
                                         p_main_amount          in number,
                                         p_INT_RATIO            in number,
                                         p_int_calc_type        in varchar2,
                                         p_schedule_update_type in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_acc_type` | IN | Declared account-type input; not used to select the hardcoded MAIN/INT rows |
| `p_main_amount` | IN | Initial remaining principal before first future installment |
| `p_INT_RATIO` | IN | Interest rate divided by 100 in the period formula |
| `p_int_calc_type` | IN | Day-count basis passed to GLBL_FAIZ.DAY_COUNT_BASIS_NEW |
| `p_schedule_update_type` | IN | 3 carries interest over zero-outstanding-principal rows; 4 assigns period interest directly |

**Dependencies:** GLBL.GETSYSDATE, GLBL_FAIZ.DAY_COUNT_BASIS_NEW, LOAN_PAYMENT_PLAN. See [Dependency register](dependencies.md).

**Errors:** Unsupported non-NULL mode invokes R; SQL and calculation errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="do-schedule-allignment"></a>
#### do_schedule_allignment

**Type:** Procedure

**Description**

Applies a supplied positive payment to existing standard loan-plan installments in ascending maturity-date order, closing fully paid rows and updating a partially paid row. It changes schedule data only; it does not itself debit a payment account or create accounting entries.

##### 1. Payment sign and row selection

Initialize a local remaining amount to ABS(P_PAYMENT_AMOUNT). A strictly positive input enters allocation. A negative input invokes R; zero or NULL does not enter either processing branch.

Join LOAN_PAYMENT_PLAN to LOAN_ACC_TYPES_PR by ACC_TYPE. Select rows with HAS_PAYMENT_PLAN_YN = Y, exact document and account type, and IS_CLOSED = N. Order by PLAN_DATE ascending. No PLAN_DATE <= P_DATE filter is applied to this allocation cursor, so future installments can receive payments. There is no secondary ordering for equal dates.

##### 2. Full and partial installment settlement

Calculate outstanding installment amount as PAYMENT_AMOUNT minus NVL(PAID_AMOUNT,0).

| Condition | Update by document and row FID |
|---|---|
| Remaining payment >= outstanding | Set PAID_AMOUNT = PAYMENT_AMOUNT, IS_CLOSED = Y and PAID_DATE = P_DATE; subtract outstanding from remaining payment |
| Remaining payment < outstanding | Add remaining payment to NVL(PAID_AMOUNT,0), set PAID_DATE = P_DATE and reset remaining payment to zero |

Exit when the remaining amount equals zero. The partial branch leaves IS_CLOSED unchanged. No independent validation of the outstanding amount's sign or nullability is present.

Example: for installments of 100 and 200 with previously paid amounts 30 and 0 respectively, a payment of 120 closes the first row by allocating 70 and allocates the remaining 50 to the second. The second row remains open with 150 outstanding. This is an illustrative calculation, not a runtime result.

##### 3. Zero-amount cleanup

After the positive-payment loop, update every LOAN_PAYMENT_PLAN row for the same document where PLAN_DATE <= P_DATE and PAYMENT_AMOUNT = 0. Set IS_CLOSED = Y and PAID_DATE = NULL. This cleanup is not limited to P_ACC_TYPE or rows that were previously open. It does not run when the input amount is zero, NULL or negative.

##### 4. Unallocated remainder and transaction scope

No final check rejects a positive remaining payment after all eligible rows have been exhausted; no remainder is returned. The method does not change scheduled PAYMENT_AMOUNT or perform accounting postings. It contains direct UPDATE statements but no explicit COMMIT, ROLLBACK or local exception handler. Callers must establish the validity of the requested payment and handle transaction atomicity.

**Source reference:** Body lines 8744–8792.

**Signature**

```sql
Procedure do_schedule_allignment(p_doc_no         In Varchar2,
                                   p_payment_amount In Number,
                                   p_acc_type       In Varchar2,
                                   p_date           In Date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_payment_amount` | IN | Positive amount to allocate; negative invokes R; zero/NULL is a no-op |
| `p_acc_type` | IN | Exact account type used for the allocation cursor, not the zero-amount cleanup |
| `p_date` | IN | PAID_DATE value and cutoff for zero-amount cleanup; not an allocation-date cutoff |

**Dependencies:** LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, R. See [Dependency register](dependencies.md).

**Errors:** Negative payment amount invokes R; SQL errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="do-com-schedule-allignment"></a>
#### do_com_schedule_allignment

**Type:** Procedure

**Description**

Adjusts the commission repayment schedule for collection or cancellation of collection. Positive amounts are distributed to the oldest active installments; negative amounts reverse previously paid amounts starting from the latest installment. No journal entry is created by this routine.

##### 1. Resolve facility and initial amount

Select grouped facility identity and SUM(NVL(KR_KOM_GELIR,0)) from KRD_TESIS joined to CS_ACCOUNT by customer/account number and subaccount in (KREDI_HESAP_NO, TAKIP_HESAP_NO). Use SENED_NO = NVL(P_DOC_NO,SENED_NO). The join has no explicit branch predicate and the aggregate is over the joined rows, not distinct facilities. A facility with multiple matching account rows can therefore contribute its commission value multiple times.

The SELECT INTO must yield one group. NO_DATA_FOUND invokes GLOG.ASSERT# with G_MESG('KREDI_HESAPNO_EKNO', P_DOC_NO) and code 2034. Multiple groups are not caught by this local handler. Passing NULL as document does not establish a safe batch-processing mode: the scalar lookup can return multiple groups. The initial running amount is the resulting aggregate D_KRD_TUT.

##### 2. Mode dispatch

| Input amount | Option code | Active processing |
|---|---|---|
| Positive | T | Collection |
| Positive | Other or NULL | No schedule-row update |
| Negative | T or K | Collection cancellation |
| Negative | Other or NULL | No schedule-row update |
| Zero or NULL | Any | No schedule-row update |

The facility lookup precedes all these branches. For any positive input with P_MIG_STATUS = 1, add the input amount to the local running commission amount before option-specific processing. This migration adjustment does not directly update the facility table.

##### 3. Positive collection (T)

Select KRD_KOM_PLAN_DETAY rows for the resolved document and exact ANAPARA_FAIZ = P_PLAN_TYPE with NVL(DURUM,'A') = A. Order by VADE ascending. No cutoff at the logical date is applied.

For each installment let outstanding = TAKSIT_TUTAR - NVL(ODENEN_TUTAR,0). If the remaining payment covers outstanding, subtract it from D_KRD_TUT, set DURUM = T, ODENEN_TUTAR = TAKSIT_TUTAR, ISL_TAR = GLBL.GETSYSDATE, SON_OD_TUT = the original P_AMOUNT and SON_QALIQ = D_KRD_TUT. Subtract outstanding from the remaining payment.

Otherwise subtract the remaining payment from D_KRD_TUT, increase ODENEN_TUTAR by the remaining payment, update ISL_TAR, SON_OD_TUT and SON_QALIQ identically, and set remaining payment to zero. The partial branch does not change DURUM. Exit when the remaining payment equals zero.

SON_OD_TUT stores the original operation amount on each updated row, not the amount allocated specifically to that row.

##### 4. Negative collection cancellation (T or K)

Initialize remaining reversal to -P_AMOUNT. Select matching document/plan-type rows with DURUM NOT IN ('I') and NVL(ODENEN_TUTAR,0) > 0, ordered by VADE descending. NULL DURUM does not satisfy the NOT IN predicate.

If the remaining reversal covers the row's paid amount, add that paid amount to D_KRD_TUT, set DURUM = A, ODENEN_TUTAR = 0, SON_OD_TUT = NULL and SON_QALIQ = D_KRD_TUT. Otherwise add the remaining reversal to D_KRD_TUT, set DURUM = A, reduce ODENEN_TUTAR by that amount, clear SON_OD_TUT and update SON_QALIQ. Decrease or clear the remaining reversal accordingly and exit when it equals zero. The cancellation updates do not reset ISL_TAR.

##### 5. Worked example

Assume a valid single facility lookup, two active installments of 60 and 40, both unpaid, and an initial D_KRD_TUT of 100. A collection of 75 (option T, migration status 0) closes the first installment at 60 paid, with SON_QALIQ = 40, and partially pays the second by 15, with SON_QALIQ = 25. Both rows receive SON_OD_TUT = 75.

For a separate cancellation of 20 against these paid amounts, the latest installment's 15 is reversed first and another 5 is reversed from the earlier installment. The resulting paid amounts are 55 and 0. The running SON_QALIQ depends on the initial facility aggregate at the time of cancellation, not on a previously saved local variable.

##### 6. Transaction and validation boundaries

Neither the collection nor cancellation path checks for an unallocated remainder at the end. The routine does not explicitly validate option codes, plan types, dates or negative installment balances. UPDATE predicates use SENED_NO, ANAPARA_FAIZ and FID. There is no explicit COMMIT or ROLLBACK. It does not directly modify facility balances or create journal entries. [do_commission_recognition](#do-commission-recognition) invokes this procedure for commission-recognition schedule adjustment.

**Source reference:** Body lines 8794–8913.

**Signature**

```sql
Procedure do_com_schedule_allignment(p_doc_no      In Varchar2,
                                       p_option_code In Varchar2,
                                       p_amount      In Number,
                                       p_plan_type   In Varchar2,
                                       p_mig_status  In Number Default 0);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Facility/commission schedule document; NULL may make the initial scalar lookup ambiguous |
| `p_option_code` | IN | T for positive collection; T/K for negative cancellation |
| `p_amount` | IN | Signed operation amount: positive collection, negative cancellation |
| `p_plan_type` | IN | Exact ANAPARA_FAIZ selector |
| `p_mig_status` | IN | 1 adds positive input to the initial running commission total; default 0 |

**Dependencies:** KRD_TESIS, CS_ACCOUNT, KRD_KOM_PLAN_DETAY, GLBL.GETSYSDATE, GLOG.ASSERT#, G_MESG. See [Dependency register](dependencies.md).

**Errors:** Missing facility/account group invokes GLOG.ASSERT#; other SQL errors propagate. Unsupported option codes do not explicitly raise an error. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-special-schedule"></a>
#### get_special_schedule

**Type:** Procedure

**Description**

Recalculates a special repayment schedule in ODEME_PLAN_TMP2, respecting user-entered principal or combined-payment overrides. Unlike the standard and annuity pipelined functions, it updates existing temporary rows directly and returns no collection.

##### 1. Determine schedule counts and starting amount

At each retry, query ODEME_PLAN_TMP2 without a document filter. Count all rows and count rows for which NVL(ANAPARA_ORG,0) + COALESCE(CEMI_ORG,0) = 0. These become L_MAIN_PAY_MONTHS and L_NOT_SPECIAL_MONTHS respectively. The latter count is used as the number of ordinary annuity periods. Correct isolation of the temporary workspace is therefore important; table/session behavior is not established by the supplied package.

Set remaining principal to P_OFFER_AMOUNT and previous calculation date to P_BEGIN_DATE. Initialize working annuity from P_ANNUITY_AMOUNT. If NULL, calculate:

`ROUND(remaining principal × rate × (1 + rate/1200)^n / (((1 + rate/1200)^n - 1) × 1200), 2)`

Here n is the ordinary-period count and rate is the input annual percentage. Any exception in this calculation falls back to remaining principal × (1 + P_INT_RATIO) / total row count. This fallback uses the input percentage directly without dividing by 100. Errors in that fallback are not caught again locally.

##### 2. Select rows and calculate interest

Iterate only rows for P_DOC_NO in ascending ANAPARA_ODE_TAR. The cursor selects ROWNUM RN in the same query as ORDER BY, so the assigned RN is not necessarily a chronological row number. Row count tests use the earlier table-wide count.

For a payment date different from GLBL.GETSYSDATE, calculate two-decimal interest as remaining principal × P_INT_RATIO / 100 × DAY_COUNT_BASIS_NEW(previous date, payment date, convention) and add the prior accumulator. If RN = 1 and NVL(P_REMAIN_INT_AMOUNT,0) > 0, add that remaining interest. When the interest grace flag is X, retain the accumulator without payment; for Y, retain it unless P_CALC_INT_INT_GRACE = N, which clears it. For other flag values, transfer the accumulator to payable interest and reset it.

For a row dated exactly the logical business date, preserve the existing FAIZ_T_TUTAR and ANAPARA_T_TUTAR; do not perform the preceding recalculation on that row.

##### 3. Principal payment precedence

For rows not on the logical date, branch by original user-entered values:

| Condition | Principal |
|---|---|
| ANAPARA_ORG defaults to zero or CEMI_ORG is nonzero, and principal grace X/Y | 0 |
| Same outer condition, no combined override, and not grace | GREATEST(working annuity - payable interest,0) |
| Same outer condition, combined override nonzero, and not grace | GREATEST(CEMI_ORG - payable interest,0) |
| Otherwise | Original ANAPARA_ORG |

Within the first three cases, RN equal to total row count forces principal to remaining amount, overriding the earlier grace/combined-payment decision. The original-principal branch does not use that final-row override. Round principal to two decimals.

Example: with working annuity 110 and payable interest 10, an ordinary eligible row uses principal 100. A combined override of 90 uses principal 80; an explicit original principal of 60 (without a combined override) uses 60. These examples assume nonfinal rows outside the logical date and no principal grace.

##### 4. Update the temporary schedule

Reduce remaining principal through GREATEST(remaining - principal,0). Update the current ROWID in ODEME_PLAN_TMP2: ANAPARA_T_TUTAR, FAIZ_T_TUTAR, ANAPARA_KALAN_TUTAR and CEMI_ODENIS = principal + interest. Advance the previous calculation date.

When remaining principal is zero or less, subtract (total row count - RN) × working annuity from the remaining variable and exit the loop. This synthetic negative remainder represents early payoff relative to the row count. The method does not explicitly clear untouched later rows on early exit.

##### 5. Iterative adjustment

Increment the simulation counter. At 333 iterations, return immediately. If the remaining variable is zero, obtain the maximum difference between CEMI_ODENIS and the working annuity on the document's latest ordinary-override-free payment date, defaulting to zero.

When remaining/difference is nonzero and adding ROUND(remaining / ordinary-period count, 2) changes the working annuity, update it by that amount and retry through GOTO. The ABS(...) >= 0 condition is not a positive tolerance; the effective convergence check is whether the rounded adjustment changes the annuity. The routine may adjust even an explicitly supplied initial P_ANNUITY_AMOUNT. A zero ordinary-period count can cause division by zero.

##### 6. Effects and limitations

This procedure writes directly to ODEME_PLAN_TMP2 on each simulation and may overwrite those rows on retries. It does not insert missing rows, post journals, or directly update a permanent loan plan. There is no explicit COMMIT or ROLLBACK or outer exception handler. A normal return after the iteration cap does not certify exact convergence or a fully paid schedule.

**Source reference:** Body lines 10837–10992.

**Signature**

```sql
Procedure get_special_schedule(p_doc_no             In Varchar2,
                                 p_begin_date         in Date Default Glbl.Getsysdate,
                                 p_offer_amount       In Number,
                                 p_int_ratio          In Number,
                                 p_int_calc_type      in varchar2,
                                 p_calc_int_int_grace in varchar2,
                                 p_annuity_amount     in Number Default Null,
                                 p_remain_int_amount  in number default 0);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_begin_date` | IN | Initial calculation start date |
| `p_offer_amount` | IN | Initial remaining principal |
| `p_int_ratio` | IN | Annual percentage used in accrual and initial annuity calculation |
| `p_int_calc_type` | IN | Day-count convention |
| `p_calc_int_int_grace` | IN | N clears accrued interest on Y grace rows; original parameter spelling preserved |
| `p_annuity_amount` | IN | Optional initial annuity; may be adjusted by retry logic |
| `p_remain_int_amount` | IN | Positive amount added when cursor RN equals one |

**Dependencies:** ODEME_PLAN_TMP2, GLBL.GETSYSDATE, GLBL_FAIZ.DAY_COUNT_BASIS_NEW. See [Dependency register](dependencies.md).

**Errors:** No explicit public business error; initial annuity calculation has a catch-all fallback, other calculation and DML failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-created-schedule"></a>
#### get_created_schedule

**Type:** Procedure

**Description**

Replays saved schedule-generation parameters through CREATE_SCHEDULE. It does not retrieve already-calculated installment rows or return a schedule collection directly.

##### 1. Retrieve saved parameter record

SELECT * INTO a CREATE_SCHEDULE_PARAMETRS row where FID equals P_FID. NO_DATA_FOUND invokes R with the supplied identifier. Duplicate rows and other query errors are not handled by that specific exception handler.

##### 2. Deserialize rate configuration

Initialize LOAN_FLOW_RATE_TAB and LOAN_STOP_RATE_TAB. If the stored flow-rate JSON column is non-NULL, parse it through APEX_JSON.PARSE, obtain the count of loan_flow_rate_tab and iterate its 1-based elements. Construct each LOAN_FLOW_RATE_TYPE from:

| JSON element field | Getter |
|---|---|
| begin_date, end_date | APEX_JSON.GET_DATE |
| offer_amount, int_ratio | APEX_JSON.GET_NUMBER |
| main_pymt_period, int_pymt_period | APEX_JSON.GET_NUMBER |

Parse the separate non-NULL stop-rate JSON column and construct LOAN_STOP_RATE_TYPE elements from begin_date and end_date under loan_stop_rate_tab. If either saved JSON column is NULL, set that corresponding collection to NULL rather than returning the originally initialized empty collection. The code does not independently validate the JSON structure, date coverage or overlapping rate intervals.

##### 3. Replay the saved generation request

Forward the saved schedule number, collection name, FK_ID, document, memorandum, customer and transaction ID; start/principal/interest/maturity dates and preferred payment day; offer and overdue amounts; rate, convention, annuity limits, minimum principal amount, remaining interest; grace patterns, payment periods, product, same-annuity and interest-in-grace flags, return type and reconstructed collections to [create_schedule](#create-schedule).

The procedure passes these values as named arguments. Parameters of CREATE_SCHEDULE not included in this call retain their declared defaults. This is regeneration from the saved request; the resulting rows and side effects can depend on current data, calendar and generator behavior. It is not a snapshot guarantee.

##### 4. Output, errors and transaction scope

The procedure has no OUT parameter or direct INSERT/UPDATE/DELETE/COMMIT/ROLLBACK. Its actual schedule persistence, collection changes and transaction behavior are delegated to CREATE_SCHEDULE. JSON errors and downstream failures can propagate. The only explicit local application error is a missing saved FID.

**Source reference:** Body lines 10993–11079.

**Signature**

```sql
Procedure get_created_schedule(p_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_fid` | IN | Saved generation-parameter record FID, not an installment-row identifier |

**Dependencies:** CREATE_SCHEDULE_PARAMETRS, APEX_JSON, LOAN_FLOW_RATE_TYPE, LOAN_STOP_RATE_TYPE; [create_schedule](#create-schedule). See [Dependency register](dependencies.md).

**Errors:** Missing saved record invokes R; other lookup, JSON and delegated errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="create-schedule"></a>
#### create_schedule

**Type:** Procedure

**Description**

Orchestrates repayment-plan generation from product and schedule-type configuration, normalized rate periods and caller parameters. It writes generated installments into ODEME_PLAN_TMP and optionally copies them into an APEX collection. It is the integration entry point for the standard and annuity algorithms, not a payment or journal-posting routine.

##### 1. Initialize working values and clear the temporary plan

Normalize P_INT_RATIO and P_REMAIN_INT_AMOUNT to zero when NULL. Uppercase the interest convention, defaulting it to X for validation. Only strictly positive explicit annuity and maximum-annuity amounts are retained; other values become NULL. The working payment day defaults to the day of P_MAIN_PYMT_DATE. Working payment periods initially default to one, and the grace patterns are copied into VARCHAR2(100) variables.

P_SAME_ANNUITY is inverted into the annuity algorithm's P_OWN_ANNUITY flag: NVL(P_SAME_ANNUITY,'N') = N gives Y; all other values give N. Before validation, DELETE from ODEME_PLAN_TMP where SENED_NO = P_DOC_NO. An explicitly NULL document does not match rows through equality; the default document when omitted is XXX.

##### 2. Persistent request logging

The private LOG_PARAMETRS procedure is declared PRAGMA AUTONOMOUS_TRANSACTION. It inserts a request record into CREATE_SCHEDULE_PARAMETRS, obtains its FID and commits independently of the caller. It records the original inputs for schedule type, identities, dates, monetary amounts, interest convention, grace and periodicity settings and flags.

The serialization blocks for flow-rate and stop-rate input collections are commented out. The corresponding CLOB locals are not populated in the active path, so these fields are inserted as NULL. P_LAST_INT_CALC_DATE, P_REST_MAIN_PAY_AMOUNT, P_REST_MAIN_PAY_MONTHS and P_SPECIAL_DATES are not recorded by this INSERT. Consequently [get_created_schedule](#get-created-schedule) cannot be assumed to reproduce every input of a request logged by the current implementation. The autonomous log persists even when subsequent schedule generation fails or the caller rolls back.

##### 3. Main input validation and product configuration

| Validation | Active condition |
|---|---|
| First payment dates | Both principal and interest start dates must be non-NULL |
| Payment-day consistency | Different days of month, neither date equal to maturity, and either P_PYMT_DAY is NULL or the month numbers are equal |
| Interest convention | ACT/ACT, ACT/360, ACT/365, 30/360, 30/365 or 30/360 AZ |
| Start date | P_BEGIN_DATE must not exceed the earlier first payment date |
| Maturity | P_END_DATE must be non-NULL |

Failures invoke R, with configured GNI_MESSAGE text for convention/start-date checks. These are the explicit validations; there is no separate general positive-principal or positive-rate validation in this routine.

Product 50001 activates mortgage mode and replaces the working maturity with TRUNC(P_END_DATE,'MM'). Retrieve one LOAN_SCHEDULE_TYPES row by SCHEDULE_NO; lookup failure invokes R. Retrieve the working-day setting from PKRD_TURKOD_PR: NVL(QEYRI_IS_GUNU,1) = 2 gives Y, otherwise N. Any product lookup exception defaults this flag to Y.

##### 4. Payment counts and already-accrued interest interval

Calculate principal and interest period counts separately using GET_PLAN_MONTH_COUNT with their respective first-payment dates, working maturity, day-count convention, working-day flag and the original P_PYMT_DAY. Clamp each count to at least one.

If P_LAST_INT_CALC_DATE is non-NULL and >= P_BEGIN_DATE, initialize the stop-rate collection if necessary and append a stop interval from P_BEGIN_DATE through P_LAST_INT_CALC_DATE + 1. This is passed into the calculation engine to represent an already-calculated interval; the exact treatment is governed by the engine's GET_FACTOR implementation, not by an independent accrual adjustment in this wrapper.

If the flow-rate collection is NULL or empty, construct a single LOAN_FLOW_RATE_TYPE spanning P_BEGIN_DATE to the working maturity, with NULL offer amount, normalized scalar rate and the initially normalized payment periods.

##### 5. Normalize flow-rate boundaries and schedule rules

Process the flow collection in its supplied order. Require the first begin date to equal P_BEGIN_DATE, the last end date to cover at least the working maturity and each subsequent begin date to equal the previous normalized end date. Nonfinal original END_DATE values are increased by one day; the final endpoint is unchanged. Thus original contiguous inclusive ranges such as 1–31 January and 1–28 February become calculation boundaries 1 January–1 February and 1–28 February.

For every normalized record:

- Set OFFER_AMOUNT to NULL even if the original collection supplied a split amount.
- Set INT_RATIO to NVL(original interval ratio,P_INT_RATIO).
- Initially take payment periods from the original scalar P_MAIN_PYMT_PERIOD and P_INT_PYMT_PERIOD, not the supplied interval fields. Reject NULL/zero at this stage, before applying schedule-type overrides.

Apply schedule-type metadata to the grace patterns and periods:

| Configuration | Override |
|---|---|
| GRACE_TYPE = NONE | Both grace patterns from configuration |
| GRACE_TYPE = MAIN | Interest grace from configuration; retain principal input |
| GRACE_TYPE = INT | Principal grace from configuration; retain interest input |
| DYNAMIC_PERIOD = NONE | Both periodicities from configuration |
| DYNAMIC_PERIOD = MAIN | Interest periodicity from configuration |
| DYNAMIC_PERIOD = INT | Principal periodicity from configuration |

For principal period -1, set principal grace to 1-(principal count minus one) when count > 1; in this branch the principal period remains -1. Otherwise clear the grace pattern and change the period to 1. For interest period -1, convert the period to 1 and set a corresponding interest grace range when count > 1, or clear the pattern otherwise. The record is reconstructed with these values. The local scalar payment periods are cleared when there is more than one flow segment; the engines receive the normalized collection.

##### 6. Select the generation engine

| Condition | Source of installments |
|---|---|
| Non-NULL P_MEMORANDUM_ID and P_SCHEDULE_NO = 2 | GET_SCHEDULE_FROM_MEMO |
| No inserted memorandum rows and configured SCHEDULE_TYPE = ANNUITY | GET_ANNUITY_SCHEDULE |
| No inserted memorandum rows and configured SCHEDULE_TYPE = STANDART | GET_STANDART_SCHEDULE |

The memorandum path records SQL%ROWCOUNT after applying its output filter, so zero retained memorandum rows permit fallback to a configured engine. There is no explicit ELSE error for other schedule-type values and no direct dispatch to GET_SPECIAL_SCHEDULE in this procedure.

The annuity call forwards the normalized positive explicit/maximum annuity, mortgage flag, own-annuity flag, rest-principal settings, remaining interest, rate/stop collections and special dates. The standard call forwards the minimum principal amount and corresponding standard settings. See [get_annuity_schedule](#get-annuity-schedule), [get_standart_schedule](#get-standart-schedule) and [get_schedule_from_memo](#get-schedule-from-memo) for the algorithms.

##### 7. Persist temporary rows and apply return filtering

Insert the engine's principal amount, principal date, interest amount, the same date as interest date, P_DOC_NO, remaining principal and grace flags into ODEME_PLAN_TMP. For NO_ZERO retain rows with ABS(principal) + ABS(interest) > 0 or concatenated grace flags containing Y. Other non-NULL return types retain all rows. A NULL return selector is not equivalent to a non-NO_ZERO value: in memorandum/annuity branches the filter is not true; in the standard branch its OR structure can still retain rows with a Y grace flag.

For example, under NO_ZERO, a row containing principal 0, interest 0 and grace flags N/N is omitted; the same amounts with Y/N are retained. A row with principal 300 and interest 10 is retained. Filtering is based on the engine output before the next configuration-based updates.

##### 8. Apply payment-plan switches and optional APEX output

If MAIN_BY_SCHEDULE = N, set ANAPARA_T_TUTAR to zero and ANAPARA_KALAN_TUTAR to P_OFFER_AMOUNT. If INT_BY_SCHEDULE = N, set FAIZ_T_TUTAR to zero. Both UPDATE statements have no document predicate. Their actual scope depends on the contents and isolation of ODEME_PLAN_TMP; the code does not restrict these statements to the newly generated document.

When P_COLL_NAME is supplied, invoke APEX_050000.WWV_FLOW_COLLECTION.DELETE_MEMBERS for that collection, attribute 2 and value P_DOC_NO. Then call SET_DATA_FROM with a dynamic SELECT of all ODEME_PLAN_TMP rows, a literal NEW_SENED_NO derived from P_DOC_NO (or the string null), and CEMI_ODENISH equal to principal plus interest. The SELECT also lacks a document predicate. The document is concatenated into SQL text without local escaping. The collection mapping and workspace isolation depend on the delegated service and database setup.

##### 9. Transaction and error boundaries

The ordinary procedure does not explicitly commit or roll back its temporary-plan DML. If an exception reaches its outer handler, capture SQLERRM and call the autonomous UPD_LOG_ERROR procedure to store ERR_TEXT and DBMS_UTILITY.FORMAT_ERROR_BACKTRACE in the logged request row, then re-raise. The error-log update commits independently. A failure in declaration-time initialization or in autonomous logging itself is not guaranteed to produce a complete diagnostic record.

P_FK_ID, P_CUSTOMER_NO and P_TX_FID are recorded in the request log but do not directly filter the generated schedule rows. This wrapper does not verify an end-to-end zero remaining balance or post accounting entries. It relies on configured engines and caller-side persistence/validation.

**Source reference:** supplied Body lines 11080–11640 (CREATE_SCHEDULE, before private CREATE_OVERDRAFT_LOANS).

**Signature**

```sql
procedure create_schedule(p_schedule_no          number,
                            p_coll_name            varchar2 default null,
                            p_fk_id                number default null,
                            p_doc_no               varchar2 default 'XXX',
                            p_memorandum_id        varchar2 default null,
                            p_customer_no          number default null,
                            p_tx_fid               number default null,
                            p_begin_date           date default glbl.getsysdate,
                            p_last_int_Calc_Date   date default glbl.getsysdate - 1,
                            p_main_pymt_date       date,
                            p_int_pymt_date        date,
                            p_pymt_day             number default null,
                            p_end_date             date,
                            p_offer_amount         number,
                            p_ovd_main_amount      number default 0,
                            p_int_ratio            number,
                            p_int_calc_type        varchar2,
                            p_annuity_amount       number default null,
                            p_max_annuity_amount   number default null,
                            p_min_main_pay_amount  number default null,
                            p_remain_int_amount    number default 0,
                            p_main_grace_period    varchar2 default null,
                            p_int_grace_period     varchar2 default null,
                            p_main_pymt_period     number default 1,
                            p_int_pymt_period      number default 1,
                            p_product_code         number default null,
                            p_same_annuity         varchar2 default 'N',
                            p_calc_int_in_grace    varchar2 default 'Y',
                            p_return_type          varchar2 default 'NO_ZERO',
                            p_rest_main_pay_amount number default null,
                            p_rest_main_pay_months number default null,
                            p_loan_flow_rate_tab   LOAN_FLOW_RATE_TAB default null,
                            p_loan_stop_rate_tab   LOAN_STOP_RATE_TAB default null,
                            p_special_dates        loan_special_dates_tab default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_schedule_no` | IN | Schedule-type configuration key; 2 also permits memorandum-plan retrieval |
| `p_coll_name` | IN | Optional APEX collection populated through SET_DATA_FROM |
| `p_fk_id` | IN | Foreign-key context recorded in the request log |
| `p_doc_no` | IN | Loan document identifier |
| `p_memorandum_id` | IN | Optional memorandum identifier for schedule number 2 |
| `p_customer_no` | IN | Customer identifier |
| `p_tx_fid` | IN | Transaction identifier |
| `p_begin_date` | IN | Accrual start and required first flow-segment boundary |
| `p_last_int_Calc_Date` | IN | Adds a stop interval through this date + 1 when on/after start; not logged by the active INSERT |
| `p_main_pymt_date` | IN | First principal-payment date; required |
| `p_int_pymt_date` | IN | First interest-payment date; required |
| `p_pymt_day` | IN | Preferred day; working value defaults to principal start day |
| `p_end_date` | IN | Maturity; product 50001 truncates the working date to month start |
| `p_offer_amount` | IN | Principal amount sent to calculation engine |
| `p_ovd_main_amount` | IN | Overdue principal passed to engine |
| `p_int_ratio` | IN | Scalar rate; working NULL default zero |
| `p_int_calc_type` | IN | Supported day-count convention, uppercased |
| `p_annuity_amount` | IN | Explicit annuity retained only if positive |
| `p_max_annuity_amount` | IN | Maximum annuity retained only if positive |
| `p_min_main_pay_amount` | IN | Minimum principal payment for standard engine |
| `p_remain_int_amount` | IN | Initial accrued interest, NULL becomes zero |
| `p_main_grace_period` | IN | Principal grace pattern subject to schedule configuration |
| `p_int_grace_period` | IN | Interest grace pattern subject to schedule configuration |
| `p_main_pymt_period` | IN | Scalar principal periodicity subject to schedule overrides |
| `p_int_pymt_period` | IN | Scalar interest periodicity subject to schedule overrides |
| `p_product_code` | IN | Product controls mortgage mode and working-day rule |
| `p_same_annuity` | IN | N or NULL enables engine own-annuity mode; other values disable it |
| `p_calc_int_in_grace` | IN | Interest calculation-in-grace flag forwarded to engine |
| `p_return_type` | IN | NO_ZERO filters empty nongrace rows; other non-NULL values retain all |
| `p_rest_main_pay_amount` | IN | Fixed principal amount forwarded to annuity engine; not logged |
| `p_rest_main_pay_months` | IN | Number of initial fixed-principal periods forwarded to annuity engine; not logged |
| `p_loan_flow_rate_tab` | IN | Optional ordered flow-rate records; normalized, split amounts discarded |
| `p_loan_stop_rate_tab` | IN | Optional stop intervals; may receive an additional already-calculated interval |
| `p_special_dates` | IN | Special payment dates forwarded to engines; not logged |

**Dependencies:** ODEME_PLAN_TMP, CREATE_SCHEDULE_PARAMETRS, LOAN_SCHEDULE_TYPES, PKRD_TURKOD_PR, GNI_MESSAGE, APEX_050000.WWV_FLOW_COLLECTION, SET_DATA_FROM, DBMS_UTILITY; [get_annuity_schedule](#get-annuity-schedule), [get_standart_schedule](#get-standart-schedule), [get_schedule_from_memo](#get-schedule-from-memo), [get_Plan_Month_Count](#get-plan-month-count). See [Dependency register](dependencies.md).

**Errors:** Explicit date, convention, schedule configuration, rate-boundary and periodicity errors invoke R. Outer handler logs error/backtrace autonomously and re-raises. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="update-payment-plan"></a>
#### UPDATE_PAYMENT_PLAN

**Type:** Procedure

**Description**

Regenerates repayment plans for eligible blocked online-credit contracts, adjusts loan/facility maturity and marks the blocking record as schedule-updated. The public argument is named P_DOC_NO but the active selection compares it to CONTRACT_NUMBER, not the loan document number.

##### 1. Select eligible online-credit records

Capture GLBL.GETSYSDATE as business date B. Iterate IBS.ONLINE_CRD_BLOCK records with STATE = 1, BLOCK_TYPE = 2, NVL(IS_UPD_SCHEDULE,'N') = N and CONTRACT_NUMBER = NVL(P_DOC_NO,CONTRACT_NUMBER). An explicitly NULL input permits all otherwise qualifying non-NULL contract numbers. There is no explicit date filter on the block record.

For each candidate, select SENED_NO and KREDIT_KHAT from GAIA.KRD_TEKLIF_DETAY by MUKAVELE_NO = block CONTRACT_NUMBER. The scalar lookup must return exactly one row. Only KREDIT_KHAT = KR enters the update branch; other credit-line types are skipped and remain unmarked by this method.

##### 2. Initialize fresh context and capture reversal snapshot

Allocate a transaction FID through GAIA.TRN_BROKER.GET_ID. Call INIT_GLOBAL_VARIABLES(document,TRUE) to load current loan, offer, facility and schedule header. Populate a local CREATE_SCHEDULE_PARAMETRS record with schedule number, first payment dates, preferred day, maturity, interest rate/convention, payment periods, product, same-annuity and grace-calculation flags and original offer amount.

Call CLEAR_ADDTIONAL_DATA, TABLE_LOG_OPERATION with LOAN_PAYMENT_PLAN and LOGGING, then FINALIZE_ADDTIONAL_PROCESS with the loan document and offer ID. This captures the current payment plan in the history workspace before deletion. The local record does not assign DOC_NO, TX_FID, maximum/explicit annuity, remaining interest or grace patterns; the rate/stop collections are also not initialized by the active path. The routine forwards these unassigned values instead of copying all original schedule settings.

##### 3. Regenerate schedule starting after the business date

Delete all rows from ODEME_PLAN_TMP (no document predicate). Call GAIA.LOAN_API.CREATE_SCHEDULE with the following active dates:

| Input | Value |
|---|---|
| Begin date | B + 1 |
| Principal first payment date | ADD_MONTHS_FOR_LOAN(B + 1,1) |
| Interest first payment date | Same as principal date |
| Payment day | Day-of-month of B + 1 |
| Maturity candidate | ADD_MONTHS_FOR_LOAN(B + 1,G_KTD.VADE) |
| Last interest calculation date | B |

If TO_CHAR(maturity candidate,'DY') equals SAT, add one day before passing the candidate to IBS.API_CALENDAR.GET_WORK_DAY; otherwise pass it unchanged. The weekday comparison does not supply NLS_DATE_LANGUAGE, so interpretation depends on the session's date language. The maturity adjustment helper's actual calendar rule is external.

The generator uses the original TEKLIF_TUTAR, not a refreshed accounting balance. It receives NULL local DOC_NO and TX_FID values (not the allocated transaction/document); explicitly passing NULL bypasses the generator's omitted-argument default XXX. All temporary rows are subsequently read regardless of their document value. The local L_FIRST_PYMT_DATE is calculated before the cursor but the generator recomputes the first date directly.

For example, if B is 9 December 2026 and term is 12 months, accrual starts 10 December and the first unadjusted payment date is 10 January 2027. Maturity is calculated from 10 December 2026 plus the configured term, with the stated calendar adjustment. Actual generated dates also depend on CREATE_SCHEDULE and its configuration.

##### 4. Reject tranche-based contracts and replace repayment plan

After generating the temporary schedule, reject G_KTD.WITH_TRANCHE_INFO_YN = Y through R. The rejection occurs after the snapshot and temporary-schedule preparation, not before them.

Delete all existing LOAN_PAYMENT_PLAN and LOAN_TEMPORARY_PAYMENT_PLAN rows for the actual document. Insert two rows per ODEME_PLAN_TMP row into LOAN_TEMPORARY_PAYMENT_PLAN using UNION ALL:

| Field | Principal row | Interest row |
|---|---|---|
| DOC_NO | Actual loan document | Actual loan document |
| PLAN_DATE | ANAPARA_ODE_TAR | ANAPARA_ODE_TAR |
| ACC_TYPE | MAIN mapped to current loan status | INT mapped to current loan status |
| PAYMENT_AMOUNT | ANAPARA_T_TUTAR | FAIZ_T_TUTAR |
| PAID_AMOUNT | 0 | 0 |
| IS_CLOSED | N | N |
| REMAIN_AMOUNT | ANAPARA_KALAN_TUTAR | ANAPARA_KALAN_TUTAR |
| IS_GRACE_PAYMENT | Principal grace flag | Interest grace flag |

No amount filter is applied in this UNION ALL. Thus a generated installment with principal 100 and interest 0 creates both a 100 principal row and a zero interest row, assuming both status mappings exist. All existing paid amounts and closure flags in the replaced plan are discarded by this regeneration. Copy the document's temporary-plan records into LOAN_PAYMENT_PLAN, also copying paid, overdue/transit dates and schedule-update type from the temporary records. Those fields were not explicitly set by the preceding INSERT; their values depend on target defaults or triggers.

##### 5. Update dates, register history and validate

Recompute maturity through the same calendar expression. Update KRD_TEKLIF_DETAY.LAST_INT_CALC_DATE and LAST_CALC_ACCESS_DATE to B, and BITME_TAR to the recalculated maturity. Update KRD_TESIS.VADE_TAR to the same maturity. There is no direct UPDATE of KRD_ODEME_PLAN's maturity/first-payment fields in this procedure.

Register the allocated FID as EOD using caller 2204, procedure MB block and branch 801. Create I-mode loan history for UPD_SCHEDULE with the actual document, business date, allocated FID and NULL additional-info parameter. The previously finalized JSON workspace supplies the logged payment-plan snapshot reference. Contract/facility date updates are direct DML, not registered via ADD_COLUMN_UPDATE here; the snapshot alone does not establish reversal of those date changes.

Call GET_PLAN_ERROR(document,B+1) into a VARCHAR2(100) variable. Non-NULL text invokes GAIA.R; a larger diagnostic can fail during assignment. Unlike DO_PLAN_CONTROL, this direct call does not perform its exemption-table check. Only after that validation reaches normal completion, set IS_UPD_SCHEDULE = Y on IBS.ONLINE_CRD_BLOCK rows with the selected CONTRACT_NUMBER. This UPDATE does not repeat the state, block-type or previous flag predicates and can update multiple rows.

##### 6. Transaction boundary and failure handling

The procedure directly deletes/inserts plans, updates maturity and calculation dates and changes external block flags. It has no explicit COMMIT or ROLLBACK. The outer WHEN OTHERS invokes R with the Update payment plan block prefix, SQLERRM and backtrace. There is no per-candidate catch-and-continue block; an exception reaching the outer handler exits normal cursor processing. The generator's autonomous request log may be committed independently of these plan changes.

The supplied source establishes this orchestration, not eligibility beyond the stated filters or successful cross-schema execution. In particular, a runtime test should verify the expected online-block contract selector, the intended full-principal regeneration, temporary-table isolation, history reversal and the final status/plan controls. No production test or PL/SQL change is implied.

**Source reference:** Body lines 12376–12586 (through package end).

**Signature**

```sql
PROCEDURE UPDATE_PAYMENT_PLAN(
                              P_DOC_NO             varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `P_DOC_NO` | IN | Despite its name, optional contract-number selector compared to IBS.ONLINE_CRD_BLOCK.CONTRACT_NUMBER; NULL permits all otherwise eligible records |

**Dependencies:** IBS.ONLINE_CRD_BLOCK, IBS.API_CALENDAR, GAIA.KRD_TEKLIF_DETAY, KRD_TESIS, ODEME_PLAN_TMP, LOAN_TEMPORARY_PAYMENT_PLAN, LOAN_PAYMENT_PLAN, TRN_BROKER, DBMS_UTILITY; [init_global_variables](#init-global-variables), [create_schedule](#create-schedule), [table_log_operation](#table-log-operation), [get_acc_type_by_status](#get-acc-type-by-status), [create_loan_history](#create-loan-history), [get_plan_error](#get-plan-error). See [Dependency register](dependencies.md).

**Errors:** Contract lookup, tranche rejection, schedule generation, mapping, DML or validation failures reach the outer R handler with backtrace; no explicit rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

### Functions

<a id="get-formatted-grace-from-list"></a>
#### get_formatted_grace_from_list

**Type:** Function

**Description**

Normalizes a list of numbered grace periods into sorted, compact ranges. It operates on the supplied list rather than reading loan or schedule records.

##### 1. Parse, deduplicate and order

Pass the input to IN_LIST, convert every returned COLUMN_VALUE to NUMBER, and select distinct numeric values. LEAD ordered by number identifies the next value, defaulting to the current value for the final row. The conversion requires numeric tokens; parsing details depend on IN_LIST.

##### 2. Consecutive-range compression

If the next value minus the current value equals 1, choose a hyphen; otherwise choose a comma. The working L_NUMBER tracks whether a range is open: write its start followed by a hyphen, skip intermediate consecutive values, then write its end followed by a comma and clear the working marker. Nonconsecutive singleton values are written with commas. Remove the trailing comma.

| Example input | Formatted output |
|---|---|
| 4,2,1,3,3 | 1-4 |
| 6,2,4 | 2,4,6 |
| 9,1,2,3,4,6 | 1-4,6,9 |

These examples assume IN_LIST splits the supplied comma-separated values.

##### 3. Format validation

REGEXP_LIKE checks the result against a digit-only list of single values or hyphen-separated ranges. Negative values and fractional representations do not satisfy the intended format. The routine does not separately enforce a minimum month number of 1 or a loan-term maximum. For empty output the regex condition can be NULL, and IF NOT NULL does not enter the error branch. The input and output working buffers are VARCHAR2(32000).

##### 4. Effects and errors

Invalid non-NULL output invokes R with the supported example formats. Numeric conversion, input parsing and buffer errors are not caught locally. No direct DML or transaction control.

**Source reference:** supplied Body lines 2436–2474; Specification lines 188–189.

**Signature**

```sql
function get_formatted_grace_from_list(p_period_list in varchar2)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_period_list` | IN | List of numeric period identifiers consumed by IN_LIST; duplicates are removed |

**Returns:** VARCHAR2 compact period list (for example 1-4,6,9); empty output may be NULL.

**Dependencies:** IN_LIST, Oracle numeric conversion, LEAD, REGEXP_LIKE. See [Dependency register](dependencies.md).

**Errors:** Invalid formatted result invokes R; parsing and conversion failures can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-grace-info"></a>
#### get_grace_info

**Type:** Function

**Description**

Reports grace-payment information from the standard loan payment plan. The return mode determines whether the function checks a specific payment date or summarizes future qualifying grace rows.

##### 1. Select qualifying payment-plan rows

Read LOAN_PAYMENT_PLAN for the specified DOC_NO and exact ACC_TYPE. Require IS_CLOSED = 'N' and IS_GRACE_PAYMENT = 'Y'. The default account selector A is used literally; this method does not interpret A as a wildcard for all accounts.

For HAS_GRACE, the plan date must equal P_PERIOD_END_DATE. For the other supported modes, the plan date must be strictly after GLBL.GETSYSDATE and strictly before P_PERIOD_END_DATE. Both boundaries are excluded in these modes.

Assign ROW_NUMBER ordered by PLAN_DATE to the selected grace rows, then apply the outer predicate NVL(PAYMENT_AMOUNT,0) = 0. PAID_AMOUNT is not deducted; the subtraction is commented out. Consequently a nonzero scheduled amount that has already been paid in full does not qualify. Row numbers may contain gaps after the outer filter, and tied dates have no additional ordering key.

##### 2. Output modes

| P_INFO_TYPE | Returned VARCHAR2 |
|---|---|
| HAS_GRACE | Y when at least one qualifying zero-amount grace row matches the exact date; otherwise N |
| MONTHS | Comma-separated qualifying row numbers, not actual calendar month numbers |
| PERIOD | Compact range formatting of those row numbers via GET_FORMATTED_GRACE_FROM_LIST |
| COUNT | Number of qualifying rows, implicitly converted to text |

The mode is validated against these four exact values. For the list modes, a query with no qualifying rows produces an empty/NULL list; COUNT returns the text representation of zero. PERIOD delegates empty input to the formatting helper. The query's row numbers are assigned over grace rows only, not over all installments.

##### 3. Illustrative example

Assume three future open grace rows of the requested account type fall before the period end and have scheduled amounts of 0, 50 and 0 in date order. Their qualifying row numbers are 1 and 3: MONTHS returns 1,3, PERIOD returns 1,3 and COUNT returns 2 as text. An exact-date HAS_GRACE check for the middle row returns N. This illustrates the code's filtering order rather than an executed database test.

##### 4. Dependencies and transaction effects

Reads the standard LOAN_PAYMENT_PLAN, not the tranche plan, and uses the logical business date. Unsupported non-NULL information modes invoke R; NULL is not explicitly rejected by NOT IN and can reach the end without a return. No local exception handler, direct DML, COMMIT or ROLLBACK.

**Source reference:** supplied Body lines 2476–2521; Specification lines 191–194.

**Signature**

```sql
function get_grace_info(p_Doc_No          In Varchar2,
                          p_period_end_date in date,
                          p_acc_type        In Varchar2 default 'A',
                          p_info_type       in varchar2) Return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Doc_No` | IN | Loan document number matched against LOAN_PAYMENT_PLAN |
| `p_period_end_date` | IN | Exact date for HAS_GRACE; exclusive upper bound otherwise |
| `p_acc_type` | IN | Exact plan account type; default A is literal |
| `p_info_type` | IN | HAS_GRACE, MONTHS, PERIOD or COUNT |

**Returns:** VARCHAR2 flag, row-number list, compressed period list or count according to P_INFO_TYPE.

**Dependencies:** GLBL.GETSYSDATE, LOAN_PAYMENT_PLAN; [get_formatted_grace_from_list](#get-formatted-grace-from-list). See [Dependency register](dependencies.md).

**Errors:** Unsupported non-NULL mode invokes R; lookup/formatting exceptions can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-commission-schedule"></a>
#### get_commission_schedule

**Type:** Function

**Description**

Generates a pipelined commission recognition/payment schedule by allocating a supplied total commission across monthly periods using the configured day-count convention. It calculates schedule rows without inserting them into a loan payment-plan table.

##### 1. Input dates and total duration

Initialize the working start and maturity dates through TO_DATE(P_BEGIN_DATE,'DD.MM.YY') and TO_DATE(P_END_DATE,'DD.MM.YY'). Because these inputs are already DATE values, the implicit conversion to text can depend on the session NLS date format. Compute total duration D through GLBL_FAIZ.DAYS_BETWEEN2 with the working maturity, start and P_INT_CALC_TYPE. These declaration-time expressions are evaluated before the executable validation.

The executable block invokes R through GNI_MESSAGE for missing start/end dates, a start date on or after the end date, or an amount less than or equal to zero. NULL amount is not explicitly rejected by the comparison. Rows are piped only if D is positive.

##### 2. Monthly period construction

Start with the earlier of the start month's last day and the maturity date. Advance each boundary by ADD_MONTHS(boundary,1), capped at maturity. Stop when the boundary equals maturity.

| Period | Days assigned |
|---|---|
| First, with maturity beyond the first boundary | DAYS_BETWEEN2(boundary + 1, start, convention) |
| First, with maturity at that boundary | DAYS_BETWEEN2(boundary, start, convention) |
| Intermediate | 30 |
| Final, after the first period | Day-of-month of maturity minus 1 |

The last-day subtraction is deliberate in the source comment: commission is not calculated for the final day. A period is stored only if its day count is positive. For example, a maturity on the first of a month in the final-period branch contributes zero days and creates no separate row for that period.

##### 3. Schedule posting dates

For every stored period, set ODE_TAR to GLBL_TARIH.ONCEKI_ISGUNU(LAST_DAY(boundary)+1). The actual date is resolved by the configured business calendar. This is a month-end-oriented schedule date even when the last boundary falls before calendar month-end; the code does not separately cap the returned payment date at the contractual maturity date.

##### 4. Allocation and residual settlement

Let C be the original commission, D the total duration and d_i the stored period days. For each nonfinal stored row, allocate TRUNC(C / D × d_i, 2). Maintain a running remaining commission initialized to C, subtracting each allocated amount. The last stored row receives the entire remaining commission rather than its independently calculated share.

For example, assume the day-count service returns D = 90 and the stored day counts are 30, 30 and 30, with C = 100. The installments are 33.33, 33.33 and 33.34, leaving remaining amounts 66.67, 33.34 and 0.00. This demonstrates final residual settlement; actual period days depend on the dates and convention.

No additional nonnegative clamp is applied to the final allocation. The stored period-day total is not explicitly reconciled against D, so the day-count convention and calendar behavior matter.

##### 5. Output and transaction behavior

Each PIPE ROW returns KRD_KOM_PLAN_RT with ODE_TAR (payment date), KOM_TUTAR (allocated commission), GUNSAYI (period days) and KOM_TUTAR_QALIQ (remaining commission after that row). No row is explicitly inserted or committed. The code loops between collection FIRST and LAST when D > 0; an empty collection in that branch is not separately guarded. Date, calendar, arithmetic and collection exceptions are not caught locally.

**Source reference:** supplied LOAN_API Body, lines 2963–3052; Specification, lines 229–234.

**Signature**

```sql
Function get_commission_schedule(p_begin_date    In Date,
                                   p_end_date      In Date,
                                   p_amount        In Number,
                                   p_int_calc_type in varchar2)
    Return Krd_Kom_Plan_Tt
    Pipelined;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_begin_date` | IN | Commission calculation start date |
| `p_end_date` | IN | Contractual end date; final day excluded according to period rules |
| `p_amount` | IN | Total commission to allocate; nonpositive values rejected |
| `p_int_calc_type` | IN | Day-count convention passed to GLBL_FAIZ.DAYS_BETWEEN2 |

**Returns:** Pipelined KRD_KOM_PLAN_TT rows containing payment date, installment amount, days and remaining commission.

**Dependencies:** GLBL_FAIZ.DAYS_BETWEEN2, GLBL_TARIH.ONCEKI_ISGUNU, GNI_MESSAGE, KRD_KOM_PLAN_RT. See [Dependency register](dependencies.md).

**Errors:** Missing dates, invalid date order and nonpositive commission invoke R; dependent calculation exceptions may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="add-months-for-loan"></a>
#### add_months_for_loan

**Type:** Function

**Description**

Calculates a loan schedule date using either Oracle month arithmetic or a forward search for a preferred payment day. The two branches are not equivalent for zero or negative month counts.

##### 1. No preferred payment day

When P_DAY is NULL, directly return ADD_MONTHS(P_DATE,P_MONTHS). Oracle's normal month-end adjustment applies, and a negative month count moves backward.

##### 2. Preferred payment day

When P_DAY is non-NULL, initialize a working date to P_DATE and a match counter to zero. Advance the date by one calendar day before each test. A date counts as a match when either its day-of-month equals P_DAY, or it is the month's last day and P_DAY exceeds the number of days in that month. Increment the counter for each match and return the working date when the counter equals ABS(P_MONTHS).

The search always advances forward, even for negative P_MONTHS. It counts occurrences after the input date, not calendar-month boundaries. If the preferred day occurs later in the same month, that occurrence can be the first match.

##### 3. Illustrative date scenarios

| Starting date | Months | Preferred day | Result under ordinary Gregorian calendar |
|---|---:|---:|---|
| 10 Jan 2026 | 1 | 15 | 15 Jan 2026 |
| 31 Jan 2026 | 1 | 31 | 28 Feb 2026 |
| 31 Jan 2026 | -1 | 31 | 28 Feb 2026 |
| 31 Jan 2026 | -1 | NULL | 31 Dec 2025 |

The function does not adjust to working days; callers such as GET_PLAN_MONTH_COUNT apply their own calendar handling.

##### 4. Input constraints and termination

The preferred-day loop has no iteration limit or explicit validation. A NULL date, NULL/fractional month count or a preferred day that never matches (for example zero) can prevent the equality exit condition from being reached. With zero months the routine can return the next day when the counter remains zero, or fail to reach zero again if the first tested day increments it. Callers should use a valid date, positive integer month count and a valid integer payment day for this branch. No database access, DML or transaction control occurs.

**Source reference:** supplied LOAN_API Body, lines 3054–3084; Specification, lines 236–238.

**Signature**

```sql
function add_months_for_loan(p_date   date,
                               p_months number,
                               p_day    number default null) return date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Starting date for month arithmetic or forward date scan |
| `p_months` | IN | Month offset without preferred day; absolute number of matches with preferred day |
| `p_day` | IN | Optional preferred day of month; month-end substitutes for unavailable larger day |

**Returns:** DATE computed by ADD_MONTHS or the forward preferred-day search.

**Dependencies:** Oracle ADD_MONTHS, LAST_DAY and EXTRACT; [get_Plan_Month_Count](#get-plan-month-count). See [Dependency register](dependencies.md).

**Errors:** No explicit application validation; invalid preferred-day inputs can cause nontermination or date arithmetic errors. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-plan-month-count"></a>
#### get_Plan_Month_Count

**Type:** Function

**Description**

Counts schedule-date iterations between a start and maturity date, including the initial iteration and the final boundary. The result is not simply MONTHS_BETWEEN or the count of paid installments.

##### 1. Initial duration gate

Calculate L_MUDDET with GLBL_FAIZ.DAYS_BETWEEN2 using P_END_DATE, P_START_DATE and P_INT_CALC_TYPE. Initialize the result to zero. Only a strictly positive duration enters the counting loop. The internal L_DAYS_DIFF tolerance is zero (the earlier value 15 is commented out).

##### 2. Date generation and counting

Initialize the start payment date to LEAST(P_START_DATE,P_END_DATE) and the current calculation date to that initial date. At the beginning of each loop, compute the convention-based remaining days. If the result is <= 0, set the calculation date to P_END_DATE.

Increment the month count, then exit if the calculation date equals P_END_DATE. Otherwise generate the next candidate from the original start date by calling ADD_MONTHS_FOR_LOAN(start, current count, P_PYMT_DAY). When P_WORK_DAYS = 'Y', adjust the candidate using NEXT_WORKING_DATE(candidate - 1), capped at maturity. Otherwise simply cap the unadjusted candidate at maturity.

The candidate is always calculated from the original start date with an increasing count, not by repeatedly adding one month to the previous adjusted date.

##### 3. Illustrative boundary counts

Assume positive convention-based day counts until maturity, no working-day adjustment and no preferred payment day:

| Start | End | Counted dates | Result |
|---|---|---|---:|
| 10 Jan 2026 | 10 Feb 2026 | 10 Jan, 10 Feb | 2 |
| 10 Jan 2026 | 25 Feb 2026 | 10 Jan, 10 Feb, 25 Feb | 3 |
| 10 Jan 2026 | 10 Jan 2026 | None if duration is zero | 0 |

These examples illustrate inclusive loop counting; a convention or working-day adjustment can change the sequence. Preferred-day generation may also select a day in the start month after the initial date.

##### 4. Return and limitations

Return NVL(month count,0). P_WORK_DAYS is not separately validated; any value other than exact Y uses the unadjusted branch. There is no loop iteration cap, explicit validation of the preferred day or local exception handler. The method relies on valid input and progress of the date-generation helpers. It does not read a stored payment plan, perform DML or control transactions.

**Source reference:** supplied LOAN_API Body, lines 3236–3277; Specification, lines 273–278.

**Signature**

```sql
Function get_Plan_Month_Count(p_Start_Date    In Date,
                                p_End_Date      In Date,
                                p_int_calc_type varchar2 default '30/360 AZ',
                                p_work_days     varchar2 default 'Y',
                                p_pymt_day      number default null)
    Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Start_Date` | IN | Initial schedule date |
| `p_End_Date` | IN | Maturity boundary included in the positive-duration counting loop |
| `p_int_calc_type` | IN | Day-count convention for duration and remaining-day checks |
| `p_work_days` | IN | Y enables NEXT_WORKING_DATE adjustment; other values do not |
| `p_pymt_day` | IN | Optional preferred day forwarded to ADD_MONTHS_FOR_LOAN |

**Returns:** NUMBER of counting iterations, including initial and terminal dates for a positive-duration interval.

**Dependencies:** GLBL_FAIZ.DAYS_BETWEEN2, NEXT_WORKING_DATE; [add_months_for_loan](#add-months-for-loan). See [Dependency register](dependencies.md).

**Errors:** No explicit business error; dependent date computation failures can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-plan-paid-month-count"></a>
#### get_plan_paid_month_count

**Type:** Function

**Description**

Declared as a public function for paid-month counting, but the supplied implementation does not perform that calculation. Its executable behavior must be distinguished from the commented legacy algorithm.

##### 1. Active execution

The first executable statement is R('Salaaaam'). The next statement is RETURN 0. If R raises an exception, the call terminates before returning a value. If R returns normally, the function returns zero. The exact behavior and Oracle error code of R are outside the supplied implementation.

##### 2. Unreachable and inactive logic

A later IF statement referring to the concatenation of P_DOC_NO, P_TERM and P_DATE is positioned after the unconditional RETURN 0 and is not reached on normal execution. The historical paid-plan query is commented out and is not an active implementation. None of the three inputs participates in an executed paid-month calculation.

##### 3. Caller contract

Do not interpret a returned zero as verified evidence that a loan has no paid months. It is a constant in the supplied body, not a result derived from payment history. The method has no active direct payment-plan query, DML or transaction control. It remains part of the public specification and is therefore included in the API inventory.

**Source reference:** supplied LOAN_API Body, beginning at line 3279; active entry at lines 3287–3293; Specification, lines 280–282.

**Signature**

```sql
function get_plan_paid_month_count(p_doc_no in varchar2,
                                     p_term   in number,
                                     p_date   in date) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Declared loan document identifier; not used by the active calculation path |
| `p_term` | IN | Declared loan term; not used by the active calculation path |
| `p_date` | IN | Declared reference date; not used by the active calculation path |

**Returns:** NUMBER 0 if R returns normally; otherwise the R exception may propagate. No paid-month count is calculated.

**Dependencies:** External R error helper; commented legacy query is not an active dependency. See [Dependency register](dependencies.md).

**Errors:** Invokes R with the literal message Salaaaam before the constant return; no local handler. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-plan-error"></a>
#### get_plan_error

**Type:** Function

**Description**

Validates the consistency of an existing loan repayment plan against account balances, status-dependent account mappings and projected interest. It returns a diagnostic string rather than repairing the plan. It also delegates validation for tranche-based loans.

##### 1. Prerequisites and exclusions

Resolve MAX_INT_DIFF_CORR_AMOUNT through GET_GL_VALUE and GLBL.TO_NUMBER# during local initialization. Read the contract from KRD_TEKLIF_DETAY; failure invokes R with E-001. Return an empty string (NULL in Oracle) for KR_STATUS = 'A' or product 50001. If WITH_TRANCHE_INFO_YN = 'Y', return LOAN_TRANCHE_API.GET_PLAN_ERROR with the original document/date. Neither exclusion reaches the standard-plan checks.

For other loans load KRD_ODEME_PLAN (E-002 on failure) and LOAN_SCHEDULE_TYPES by ODeme_plan_tip_lp. If the schedule-type lookup fails, record E-003 and default MAIN_BY_SCHEDULE and INT_BY_SCHEDULE to Y. Resolve the expected MAIN and INT account types from NORM to the loan's actual status via GET_ACC_TYPE_BY_STATUS.

##### 2. Balance-to-plan reconciliation

For each payment-plan-enabled account type, sum outstanding amounts from open plan rows and compare with the absolute aggregate signed debit-minus-credit balance of linked CS_ACCOUNT rows. Exclude principal/transit/overdue principal groups when MAIN_BY_SCHEDULE is not Y; similarly exclude interest groups when INT_BY_SCHEDULE is not Y. Also exclude types with active LOAN_INT_CALC_PARAMETERS for rate type INT when INT_CALC_METHOD = BY_RATIO or PEN when PEN_CALC_METHOD = BY_RATIO.

Unequal totals produce E-004. If the mismatch is for the expected principal account, disable the subsequent interest-plan calculation checks. For example, eligible scheduled debt of 950 and an account balance of 1,000 produces a difference of 50. This is a full open-plan reconciliation, not a sum limited to P_DATE.

A separate principal REMAIN_AMOUNT validation (E-005) exists in an IF block with the constant condition 1 = 2. It is disabled in the supplied implementation and cannot produce E-005 during normal execution.

##### 3. Loan status and account-type consistency

For each linked payable account with a nonzero signed balance, derive the expected account type by resolving any LOAN_ACC_TYPE_MAPPING.MAP_ACC_TYPE and then applying GET_ACC_TYPE_BY_STATUS for the actual loan status. If the stored type differs, add E-006.

Apply the equivalent mapping to all open payment-plan rows (not just payable ones). An incorrect plan account type generates E-007 with its plan date. These checks remain active even when an E-004 principal discrepancy disables interest recalculation.

##### 4. Interest recalculation prerequisites

When the interest-check flag remains true, load the stop-rate and flow-rate collections through GET_STOP_RATIO_INFO and GET_FLOW_RATIO_INFO using their default parameters. Read the current absolute principal-account balance as remaining principal. No principal account produces E-012 and disables subsequent calculation. Read the signed current interest-account balance as accumulated interest; no row defaults to zero. Multiple matching account rows are not handled by these NO_DATA_FOUND handlers.

Check every open interest-plan row for a corresponding principal row on the same date; missing principal produces E-008 and disables the detailed calculation. The matching principal row does not have to be open.

##### 5. Project interest by schedule date

Begin the calculation date at P_DATE. Iterate expected principal plan rows in ascending date order, starting from the earlier of P_DATE and the first prior open principal/interest row with positive outstanding amount (or P_DATE if none exists). The principal cursor itself does not filter closed rows.

For a fixed-rate loan, calculate remaining principal × FAIZ_ORAN / 100 × GET_FACTOR(previous date, GREATEST(plan date,P_DATE), convention). GET_FACTOR forms a distinct sorted set of start/end dates and boundaries of stop-rate intervals containing either endpoint, creates adjacent intervals using LEAD, excludes segments wholly within a stop interval and sums GLBL_FAIZ.DAY_COUNT_BASIS_NEW over the rest. It does not generally clip all stop intervals to the requested bounds; fully internal intervals that contain neither endpoint are not added as boundary points. This describes the exact helper, rather than assuming universal exclusion of all suspension periods.

For FLOW_RATE = Y, if the rate collection exists, has entries, and the plan date is not beyond the schedule maturity, accumulate interest over matching rate periods. The code handles both endpoints within a period, only the end within, only the start within, and a period strictly inside the calculation interval. When leaving a rate period it uses END_DATE + 1. It stops on an end-matching period and records E-009 and exits the principal loop if no such rate is found after scanning a nonempty applicable collection. When collection/date conditions are not met, the initialized calculated amount may stay zero; the code does not fall back to the fixed-rate formula in the FLOW_RATE branch.

##### 6. Grace, due and future interest comparisons

For each interest row on the principal plan date:
- If IS_GRACE_PAYMENT = Y, set calculated interest to zero when CALC_INT_IN_GRACE = N. A positive scheduled interest amount on any grace row generates E-013.
- Add calculated interest to the accumulated interest amount. A closed, positive interest row dated on or before P_DATE is skipped after accumulation.
- If scheduled minus paid amount is zero, do nothing further for that row.
- For plan dates on or before P_DATE, outstanding interest above accumulated interest generates E-010; subtract outstanding interest from the accumulator.
- For future nonzero rows, compare outstanding interest to the rounded accumulated interest. A difference greater than MAX_INT_DIFF_CORR_AMOUNT generates E-011; reset the accumulator afterward. The additional equality-to-P_DATE predicate in this future branch cannot be true for an ordinary non-NULL date, given the preceding <= branch.

After processing each principal row, subtract its outstanding amount from remaining principal only if it is open. Advance the previous calculation date to GREATEST(plan date,P_DATE).

Illustration: if a future interest row has 50.10 outstanding, the calculated accumulated amount is 50.00 and the configured maximum correction is 0.05, E-011 is added (difference 0.10). This assumes all prerequisites and the future-row conditions are satisfied.

##### 7. Diagnostic catalog

| Code | Condition | Treatment |
|---|---|---|
| E-001 | Contract lookup failed | R |
| E-002 | Schedule header lookup failed | R |
| E-003 | Schedule type lookup failed | Collect; use schedule flags Y |
| E-004 | Open schedule differs from account balance | Collect; principal mismatch disables interest projection |
| E-005 | Incorrect remaining principal | Disabled branch |
| E-006 | Nonzero payable balance in wrong status account type | Collect |
| E-007 | Open plan row in wrong status account type | Collect |
| E-008 | Interest row lacks matching principal row | Collect; disable interest projection |
| E-009 | Applicable variable-rate scan fails to find terminal rate | Collect; exit calculation loop |
| E-010 | Due outstanding interest exceeds accumulated amount | Collect |
| E-011 | Future interest difference above tolerance | Collect |
| E-012 | Expected principal account absent | Collect; disable projection |
| E-013 | Positive planned interest on grace row | Collect |

##### 8. Return and transaction behavior

The private ADD_ERROR increments the total count for every collected diagnostic but appends text only while the counter is below 10, so at most nine numbered detail messages are returned. When details exist, prefix them with the loan document, WTI:N and total error count. No collected errors yields NULL. R calls are distinct from collected diagnostics. The function contains no direct DML or transaction control; errors from dependent routines or unhandled queries may propagate rather than being returned as a diagnostic.

**Source reference:** supplied LOAN_API Body, lines 3339–3871 (GET_PLAN_ERROR implementation, before GET_NEW_ACC); Specification, lines 285–287.

**Signature**

```sql
Function get_plan_error(p_doc_no varchar2,
                          p_date   date default glbl.getsysdate)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_date` | IN | Reference date for due/future comparisons and interest projection; defaults to logical business date |

**Returns:** VARCHAR2 collected diagnostic report (up to nine detail messages, total count retained), NULL if no collected errors/excluded, or delegated tranche result.

**Dependencies:** GLBL, GLBL_FAIZ, KRD_TEKLIF_DETAY, KRD_ODEME_PLAN, LOAN_SCHEDULE_TYPES, LOAN_PAYMENT_PLAN, CS_ACCOUNT, LOAN_ACC_TYPES_PR, LOAN_ACC_TYPE_MAPPING, LOAN_INT_CALC_PARAMETERS, LOAN_TRANCHE_API; [get_gl_value](#get-gl-value), [get_acc_type_by_status](#get-acc-type-by-status). See [Dependency register](dependencies.md).

**Errors:** E-001/E-002 invoke R; E-003 through E-013 are collected under the conditions above (E-005 disabled); other failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-annuity-amount"></a>
#### get_Annuity_Amount

**Type:** Function

**Description**

Returns the sum of scheduled principal and interest installments on the next qualifying future payment date. It reads an existing plan rather than computing a theoretical annuity using a financial formula.

##### 1. Find the qualifying date

Use GLBL.GETSYSDATE as the reference. Find MIN(PLAN_DATE) strictly after that date among open rows of the requested document with HAS_PAYMENT_PLAN_YN = Y and account group MAIN or INT. The mode applies to individual scheduled amounts:

| P_RETURN_TYPE | Date-selection condition |
|---|---|
| NO_ZERO (default) | NVL(PAYMENT_AMOUNT,0) > 0 |
| WITH_ZERO | NVL(PAYMENT_AMOUNT,0) >= 0 |
| Other or NULL | Neither branch matches |

This is a test of the original scheduled amount, not outstanding amount after payments. The current business date is excluded.

##### 2. Aggregate the selected installment

On the selected date, sum PAYMENT_AMOUNT across all open, payment-plan-enabled MAIN and INT rows for the document. The outer query does not reapply the positivity filter, so negative or zero rows on that selected date are included. PAID_AMOUNT is not deducted, and the sum is not clamped to a positive value. No qualifying date or NULL sum returns zero via NVL.

For example, a zero-only grace date on 10 January and an open future principal/interest pair of 200 and 30 on 10 February give 230 under NO_ZERO and zero under WITH_ZERO, assuming both dates are future relative to the business date.

##### 3. Scope and effects

Reads the standard LOAN_PAYMENT_PLAN and LOAN_ACC_TYPES_PR. There is no tranche dispatch, DML, commit, rollback or local exception handling. The method does not independently validate that the schedule is an annuity.

**Source reference:** Body lines 3923–3950; Specification lines 290–292.

**Signature**

```sql
Function get_Annuity_Amount(p_Doc_No      In Varchar2,
                              p_return_type In varchar2 default 'NO_ZERO')
    Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Doc_No` | IN | Loan document identifier |
| `p_return_type` | IN | NO_ZERO selects first date with a positive scheduled amount; WITH_ZERO also accepts zero |

**Returns:** NUMBER sum of scheduled MAIN/INT amounts at the selected future date; zero if no sum.

**Dependencies:** GLBL.GETSYSDATE, LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR. See [Dependency register](dependencies.md).

**Errors:** No explicit application error; unsupported mode gives no matching date, and SQL errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-pym-startdate"></a>
#### get_Pym_Startdate

**Type:** Function

**Description**

Determines a schedule start date by preferring an existing qualifying installment and otherwise advancing the configured payment date toward a future schedule boundary.

##### 1. Calendar reference and schedule end

Let B be GLBL.GETSYSDATE, D = GLBL_TARIH.ONCEKI_ISGUNU(B) + 1, and S = D-1 when D < B, otherwise D. This establishes the reference window using the previous working day. The local month interval is GREATEST(NVL(P_PYMT_PERIOD,1),1). A NULL P_PYMT_DATE invokes R with GNI_SYSTEM_GET_PYM_STARTDATE_NULL.

Find MAX(PLAN_DATE) after D across all rows for the document, with P_LOAN_END_DATE as fallback. This is the working end E; the maximum is not restricted by account type, closed flag or supplied maturity.

##### 2. Prefer an existing plan date

Find MIN(PLAN_DATE) strictly after S for the requested document and account type. When NVL(P_PYMT_PERIOD,1) = -1, bypass closed/grace filtering. Otherwise require either an open row with P_CHECK_IS_CLOSED = Y, or P_CHECK_IS_CLOSED = N, and require IS_GRACE_PAYMENT in (N,Y). Other flag values normally match neither condition.

If an eligible date exists, return GREATEST(existing date, P_PYMT_DATE) immediately. This early return does not pass through the final lower-bound validation or the fallback date reconstruction.

##### 3. Fallback month advancement

Initialize candidate C to P_PYMT_DATE. In each iteration:
1. If GLBL_FAIZ.DAYS_BETWEEN2(E,C,'30/360 AZ') < 5, set C = E.
2. Exit when C equals E or C is later than D (the existing-date variable is NULL on this path).
3. Otherwise advance C by the normalized month interval using ADD_MONTHS.
4. If its day exceeds P_PYMT_DAY, subtract the excess days. Cap C at E using LEAST.

The five-day rule is based on the fixed 30/360 AZ convention, not necessarily actual elapsed days. A preferred day is applied in the loop only when it is smaller than the generated day.

##### 4. Reconstruct the final payment date

If C equals E, return E after validation. Otherwise combine C's month/year with P_PYMT_DAY when the original date precedes D, or with the original date's day-of-month when it does not. The NVL expression supplies a fallback month/year if C is NULL. Any exception in date reconstruction falls back to LAST_DAY(C).

If the reconstructed result is earlier than D, invoke R with GNI_SYSTEM_GET_PYM_STARTDATE_SYSDATE. No additional working-day shift or final maturity cap is explicitly applied after reconstruction.

For example, an eligible existing installment on 15 February and requested date 20 February produce 20 February via the early return. An unavailable day such as 31 in February during reconstruction uses month-end if TO_DATE raises.

##### 5. Constraints and side effects

The fallback loop has no iteration limit; a missing end date or invalid date inputs can prevent progress. The routine reads standard payment-plan rows and calendar helpers, with no direct DML, COMMIT or ROLLBACK. Only reconstruction has a local catch-all fallback; other errors can propagate.

**Source reference:** Body lines 3952–4058; Specification lines 295–302.

**Signature**

```sql
Function get_Pym_Startdate(p_Doc_No          In Varchar2,
                             p_pymt_date       In Date,
                             p_pymt_day        In Number,
                             p_pymt_period     In Number,
                             p_acc_type        In varchar2,
                             p_loan_end_Date   in date,
                             p_check_is_closed in varchar2 default 'Y')
    Return Date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Doc_No` | IN | Loan document identifier |
| `p_pymt_date` | IN | Requested base payment date; must be non-NULL |
| `p_pymt_day` | IN | Preferred day for month adjustment and fallback reconstruction |
| `p_pymt_period` | IN | Month interval; -1 bypasses existing-plan filters, fallback interval at least one |
| `p_acc_type` | IN | Exact account type for existing installment lookup |
| `p_loan_end_Date` | IN | Fallback schedule end if no future plan maximum exists |
| `p_check_is_closed` | IN | Y requires open installments; N bypasses closed filter |

**Returns:** DATE selected from existing plan or computed via fallback schedule logic.

**Dependencies:** GLBL, GLBL_TARIH, GLBL_FAIZ, GNI_MESSAGE, LOAN_PAYMENT_PLAN. See [Dependency register](dependencies.md).

**Errors:** Missing base date or reconstructed date earlier than calendar reference invokes R; reconstruction exceptions fall back to month-end. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="is-payment-date"></a>
#### is_Payment_Date

**Type:** Function

**Description**

Checks whether any standard payment-plan row exists within a calendar interval ending on the requested date, rather than testing only an exact-day payment.

##### 1. Calendar window

Calculate lower boundary L = GLBL_TARIH.ONCEKI_ISGUNU(P_DATE) + 1. Count LOAN_PAYMENT_PLAN rows matching DOC_NO with PLAN_DATE BETWEEN L AND P_DATE, inclusive. The actual lower boundary depends on the configured working-day calendar.

##### 2. Return rules

Return Y when at least one row exists, otherwise N; NVL also defaults the local result to N. There is no condition on account type, IS_CLOSED, grace flag, paid amount or installment amount. A closed or zero-amount plan row can therefore produce Y.

For example, assuming the previous working day for Monday 15 June is Friday 12 June, the inclusive window is 13–15 June. A row dated Sunday 14 June produces Y. This example assumes the stated calendar behavior, not an executed test.

##### 3. Scope

The method does not check tranche-specific plans or prove that payment was executed. No direct DML, transaction control or local exception handling.

**Source reference:** Body lines 4410–4421; Specification line 309–310.

**Signature**

```sql
Function is_Payment_Date(p_Document_No In Varchar2, p_Date Date)
    Return Varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Document_No` | IN | Loan document identifier matched against standard plan rows |
| `p_Date` | IN | Upper inclusive boundary and input to previous-working-day helper |

**Returns:** VARCHAR2 Y if any matching plan row exists; N otherwise.

**Dependencies:** GLBL_TARIH.ONCEKI_ISGUNU, LOAN_PAYMENT_PLAN. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; calendar or query exceptions may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-schedule-from-memo"></a>
#### get_schedule_from_memo

**Type:** Function

**Description**

Returns pipelined schedule rows based on an existing memorandum plan, preserving its scheduled principal and recalculating only the interest on the earliest principal-payment date.

##### 1. Select the source schedule

Read KRD_SCOR_ODEME_PLAN rows whose SENED_NO equals P_MEMORANDUM_ID. Determine the earliest principal-payment date through FIRST_VALUE(ANAPARA_ODE_TAR) OVER (ORDER BY ANAPARA_ODE_TAR). The inner query orders by principal payment date; consumers requiring guaranteed SQL result order should specify their own ORDER BY.

##### 2. Recalculate first-date interest

For each row whose ANAPARA_ODE_TAR equals that first date, use:

`New interest = P_INT_AMOUNT + ROUND((NVL(ANAPARA_KALAN_TUTAR,0) + NVL(ANAPARA_T_TUTAR,0)) × DAY_COUNT_BASIS_NEW(GLBL.GETSYSDATE, first date, P_INT_CALC_TYPE) × P_INT_RATIO / 100, 2)`

Every row sharing the first date receives this formula, not merely the first physical row. All other rows retain FAIZ_T_TUTAR unchanged. The original interest payment date FAIZ_ODE_TAR is selected but is not emitted as a separate output field.

Example: first-date principal installment 200, remaining principal 800, annual rate 12%, day-count fraction 1/12 and existing interest input 5 produce new interest 15 and combined payment 215. Later rows retain their original scheduled interest. This assumes the stated fraction and is not an executed database result.

##### 3. Output and effects

PIPE ROW(SCHEDULE_RT) with MAIN_PAY_DATE, MAIN_AMOUNT, calculated/preserved INT_AMOUNT, memorandum ID as DOC_NO, REMAIN_MAIN_AMOUNT, and COMMON_AMOUNT = principal + interest. Both grace flags are NULL. NULL operands are not uniformly defaulted: a NULL P_INT_AMOUNT, for example, makes the recalculated interest NULL. An unmatched memorandum returns no rows, rather than raising a missing-record error. No direct DML, COMMIT, ROLLBACK or exception handler.

**Source reference:** supplied Body lines 9694–9732.

**Signature**

```sql
function get_schedule_from_memo(p_memorandum_id varchar2,
                                  p_int_ratio     number,
                                  p_int_calc_type varchar2,
                                  p_int_amount    number) return SCHEDULE_TT
    pipelined;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_memorandum_id` | IN | Exact memorandum identifier matched to KRD_SCOR_ODEME_PLAN.SENED_NO |
| `p_int_ratio` | IN | Rate percentage applied only to rows on the earliest principal-payment date |
| `p_int_calc_type` | IN | Day-count convention for first-date interest |
| `p_int_amount` | IN | Existing interest amount added to recalculated first-date interest |

**Returns:** Pipelined SCHEDULE_TT with principal, interest, combined amount, remaining principal and date; both grace flags NULL.

**Dependencies:** KRD_SCOR_ODEME_PLAN, GLBL.GETSYSDATE, GLBL_FAIZ.DAY_COUNT_BASIS_NEW, SCHEDULE_RT. See [Dependency register](dependencies.md).

**Errors:** No explicit business validation; SQL and calculation exceptions propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-standart-schedule"></a>
#### get_standart_schedule

**Type:** Function

**Description**

Generates a standard principal-amortization schedule, distributing principal across eligible payment dates and calculating interest using the configured rate intervals and day-count basis. The public spelling STANDART is preserved. The function returns rows without directly inserting a payment plan.

##### 1. Required inputs and initialization

The initial schedule date is LEAST(P_MAIN_PYMT_DATE,P_INT_PYMT_DATE); the first accrual starts at P_BEGIN_DATE. Remaining principal starts at P_OFFER_AMOUNT and the interest accumulator starts at NVL(P_REMAIN_INT_AMOUNT,0). Monetary calculations use two-decimal rounding for scheduled payments.

Despite the default NULL on P_LOAN_FLOW_RATE_TAB, the implementation accesses element 1 and later COUNT without a fallback. A populated, suitable rate collection with valid payment periodicities is a practical prerequisite. The stop-rate collection is referenced through TABLE() in the day-count helper; no explicit validation or normalization of NULL collections occurs here.

##### 2. Count repayment periods and set principal amount

With P_WORK_DAYS = Y, initially shift the first calculation/payment boundary using NEXT_WORKING_DATE(date - 1). Obtain the total schedule count and principal count from GET_PLAN_MONTH_COUNT, clamping each to at least 1. The total count starts from the earlier payment date, while principal count starts from P_MAIN_PYMT_DATE.

Use GET_GRACE_COUNT with the first flow-rate element's principal payment period. The initial regular principal amount is:

`ROUND(GREATEST(P_OFFER_AMOUNT / (principal count - principal grace count), NVL(P_MIN_MAIN_PAY_AMOUNT,0)), 2)`

There is no explicit positive-denominator validation. See [get-plan-month-count](#get-plan-month-count) for the inclusive iteration count used here.

##### 3. Grace and payment-period classification

The private IS_CONTAIN_GRACE helper initializes the output flag to N and derives a period index as (payment index - 1) / ABS(payment period) + 1. An index <= 0 or period -1 returns OUT with flag X (the first condition concerns the original payment index). A nonintegral derived index greater than one returns PERIOD with flag X. Otherwise the helper scans IN_LIST(pattern), matching a numeric identifier or a hyphen-delimited interval and returning GRACE with flag Y on a match. A regex test on the whole pattern determines the range branch for each token. No match returns NOT; caught errors return ERR. The period-index expression is initialized before the executable block, so division by zero at initialization is not covered by that local handler. GET_GRACE_COUNT counts GRACE and PERIOD results from index 1 through payment count minus one. The final index is deliberately excluded from that count.

The principal and interest indexes remain zero until their respective starting dates are reached, then increment with each emitted schedule row. Principal is normally allocated only when the helper result is not GRACE, OUT or PERIOD. The interest branch uses the same classification with the interest periodicity. The flags returned by the helper distinguish actual grace (Y) from skipped payment periods or pre-start rows (X). The helper's ERR value is not among the three excluded codes.

##### 4. Rate segments and split offers

Initialize the current rate-segment index when the principal-payment index is at most one; advance it when the preceding payment date equals the current segment's end date and the principal index is greater than one. Exit the schedule loop if the segment index exceeds the collection count. Segment records provide begin/end dates, offer amount, rate and principal/interest periodicities.

A nonzero segment OFFER_AMOUNT activates split-offer mode, which remains active thereafter. In nonsplit mode use the overall remaining principal as the segment amount. In split mode recompute the segment principal installment with the local CALC_FOR_MONTHS_AMOUNT:

`ROUND(GREATEST(segment amount / CEIL((segment month count - grace argument) / ABS(principal period)), minimum principal amount), 2)`

The helper returns zero when the principal period is not positive. The split branch passes P_MAIN_GRACE_PERIOD (a VARCHAR2 pattern) to a NUMBER grace argument, rather than the separately counted grace months. Implicit conversion and denominator errors are therefore possible for unsuitable patterns; no alternative interpretation is invented.

At the final segment iteration, split-offer mode can force repayment of that segment's remaining principal. At the final overall iteration, force the date to maturity and principal amount to the total remaining amount.

##### 5. Interest calculation across rate intervals

For the current segment (and subsequent segments in split-offer mode), scan the rate collection. The current segment uses its remaining amount; later segments use their supplied offer amount. The contribution is:

`Applicable principal × interval INT_RATIO / 100 × GET_FACTOR(segment start, segment end, convention)`

The inner loop distinguishes: both accrual endpoints inside a rate interval; only the end inside; only the start inside; and a rate interval strictly within the accrual window. The start-inside test uses END_DATE - 1, while the end-inside test includes END_DATE. The first two cases stop the scan after processing the terminal interval. There is no explicit missing-rate error after a scan that never finds a terminal interval. Without split offers, the outer balance loop stops after its first iteration.

The local GET_FACTOR constructs a distinct sorted set containing the calculation start/end dates and the boundaries of stop intervals that contain either endpoint. It creates adjacent segments using LEAD, excludes segments wholly contained in a configured stop interval, and sums GLBL_FAIZ.DAY_COUNT_BASIS_NEW over the remaining segments. It does not generally intersect every stop interval with the calculation window: a stop interval entirely inside the window can fail to contribute boundary points, and an interval containing an endpoint can contribute a boundary outside the original window. This is the actual helper, not a universal stop-period subtraction algorithm.

##### 6. Interest grace and carry

Add each contribution to the accumulator, which already includes remaining interest. On an eligible interest-payment row or the final overall row, round the accumulator to two decimals, assign it to INT_AMOUNT and reset the accumulator. When payment is skipped specifically because of GRACE and P_CALC_INT_IN_GRACE = N, reset accumulated interest to zero. Skipped OUT/PERIOD rows do not independently trigger that reset.

##### 7. Balance limits and date advancement

If the planned principal payment would exhaust the current segment, cap it at that segment's remaining principal and clear the grace flag. If it would exhaust total remaining principal, mark early exit. The local minimum-payment variable is initialized with NVL(...,0), so its IS NOT NULL gate is normally true even when the public minimum parameter is omitted.

Assign the current calculation boundary as the row's payment date. Compute the next boundary from the original start payment date using ADD_MONTHS_FOR_LOAN and the increasing global payment index. Apply working-day adjustment when the source condition comparing segment index with segment month count, global index with total count, and early-exit state allows it. The first comparison literally uses TRANCHE_I != T_PAY_MONTHS, not the segment payment index. Subtract the allocated principal from overall and segment remaining balances.

##### 8. Illustrative calculation

Assume 900 principal, three eligible principal installments, one constant 12% rate segment, no grace, no stop intervals, no working-day shifts, and monthly day-count fractions of 1/12.

| Installment | Principal | Interest | Combined | Remaining principal |
|---|---:|---:|---:|---:|
| 1 | 300 | 9 | 309 | 600 |
| 2 | 300 | 6 | 306 | 300 |
| 3 | 300 | 3 | 303 | 0 |

Actual counts and dates depend on the date helpers; this example assumes exactly three eligible periods and is not a database test.

##### 9. Output, inactive inputs and limitations

Each iteration emits SCHEDULE_RT with MAIN_AMOUNT, MAIN_PAY_DATE, INT_AMOUNT, DOC_NO = STANDART, REMAIN_MAIN_AMOUNT, COMMON_AMOUNT and the two grace flags. Exit on early exhaustion, final global payment index or exhaustion of rate segments. P_OVD_MAIN_AMOUNT is copied into a local variable but does not participate in the active calculation; P_SPECIAL_DATES is not used in this implementation. Unlike the annuity function, the standard function has no explicit special-date payment override.

No direct DML, COMMIT, ROLLBACK or local exception handler. This function assumes coherent dates, nonempty rate data and compatible payment periods; it does not independently prove that every possible input produces a complete or nonnegative plan.

**Source reference:** Body lines 9806–10189; shared private grace/date-payment helpers lines 9733–9805.

**Signature**

```sql
function get_standart_schedule(p_begin_date          date default glbl.getsysdate,
                                 p_main_pymt_date      date,
                                 p_int_pymt_date       date,
                                 p_pymt_day            number default null,
                                 p_end_date            date,
                                 p_offer_amount        number,
                                 p_ovd_main_amount     number default 0,
                                 p_int_calc_type       varchar2,
                                 p_main_grace_period   varchar2 default null,
                                 p_int_grace_period    varchar2 default null,
                                 p_remain_int_amount   number default 0,
                                 p_min_main_pay_amount number default null,
                                 p_calc_int_in_grace   varchar2 default 'Y',
                                 p_work_days           varchar2 default 'Y',
                                 p_loan_flow_rate_tab LOAN_FLOW_RATE_TAB default null,
                                 p_loan_stop_rate_tab LOAN_STOP_RATE_TAB default null,
                                 p_special_dates      loan_special_dates_tab default null)
    return SCHEDULE_TT
    pipelined;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_begin_date` | IN | Starting date for accrual |
| `p_main_pymt_date` | IN | First principal-payment date |
| `p_int_pymt_date` | IN | First interest-payment date |
| `p_pymt_day` | IN | Optional preferred day forwarded to date helpers |
| `p_end_date` | IN | Final contractual payment boundary |
| `p_offer_amount` | IN | Initial overall principal to schedule |
| `p_ovd_main_amount` | IN | Declared overdue principal; assigned locally but unused by active calculations |
| `p_int_calc_type` | IN | Day-count convention used in period counting and accrual |
| `p_main_grace_period` | IN | Principal grace pattern used by private period helper |
| `p_int_grace_period` | IN | Interest grace pattern used by private period helper |
| `p_remain_int_amount` | IN | Initial accumulated interest; NULL becomes zero |
| `p_min_main_pay_amount` | IN | Minimum regular principal installment; NULL becomes zero |
| `p_calc_int_in_grace` | IN | N clears accumulated interest on actual interest grace rows |
| `p_work_days` | IN | Y enables working-day adjustment |
| `p_loan_flow_rate_tab` | IN | Rate/offer/period collection; nonempty valid collection required in practice |
| `p_loan_stop_rate_tab` | IN | Stop intervals read by local day-count factor helper |
| `p_special_dates` | IN | Declared special-date collection; not used in active standard algorithm |

**Returns:** Pipelined SCHEDULE_TT with standard principal/interest amounts, dates, remaining principal, total payments and grace flags.

**Dependencies:** GLBL_FAIZ.DAY_COUNT_BASIS_NEW, NEXT_WORKING_DATE, ITE, IN_LIST, SCHEDULE_RT, LOAN_FLOW_RATE_TAB, LOAN_STOP_RATE_TAB; [get_Plan_Month_Count](#get-plan-month-count), [add_months_for_loan](#add-months-for-loan). See [Dependency register](dependencies.md).

**Errors:** No explicit public validation; collection access, conversion, date arithmetic and zero-denominator failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="get-annuity-schedule"></a>
#### get_annuity_schedule

**Type:** Function

**Description**

Generates an annuity repayment schedule using an initial annuity formula followed by schedule simulation and, when needed, iterative adjustment. The final rows are buffered until an acceptance condition is met. The implementation includes rate intervals, grace periods, special payments, mortgage-specific first-period handling and fixed-principal rest schedules.

##### 1. Initialize the rate estimate and iteration limit

Access every element of P_LOAN_FLOW_RATE_TAB, initialize an associative-array entry keyed by the element's END_DATE and sum its INT_RATIO values. Compute R = sum of the rates / number of elements / 100. This is a simple arithmetic mean of the annual rate percentages, not a duration-weighted rate. A populated rate collection is required despite its NULL default; no zero-count or NULL-collection fallback is provided.

The initial iteration limit is NVL(P_MAX_ITERATION,0). Change it to NVL(P_MAX_ITERATION,333) if multiple rate segments exist, either first-segment payment period is greater than one, either grace pattern differs from zero, first principal and interest dates differ, the average rate equals zero, or the stop-rate collection is nonempty. Mortgage mode Y sets the limit back to zero. A later acceptance branch can increase a zero limit to 333 when the final principal is nonpositive or final interest is negative.

##### 2. Determine counts and initial annuity

For each simulation, initialize accrual start at P_BEGIN_DATE, first calculation date at LEAST(principal start, interest start), remaining principal to P_OFFER_AMOUNT and accumulated interest to NVL(P_REMAIN_INT_AMOUNT,0). Initially apply NEXT_WORKING_DATE to the calculation date when P_WORK_DAYS = Y.

Compute the overall period count N and the principal payment count through GET_PLAN_MONTH_COUNT, each with a lower bound of one; subtract the principal grace/period count from the latter to obtain G_PAY_MAIN_MONTHS. These counts are reused across retries.

The local CALC_ANNUITY uses the following starting amount A: P_OFFER_AMOUNT minus P_REST_MAIN_PAY_AMOUNT × P_REST_MAIN_PAY_MONTHS when both rest inputs are positive; otherwise P_OFFER_AMOUNT.

For R != 0:

`Initial annuity = ROUND(A × (R / 12) / (1 - (1 + R / 12)^(-N)), 2)`

For R = 0, use ROUND(A / N), with no second precision argument (integer rounding). Select the starting annuity in this order: explicit P_ANNUITY_AMOUNT, saved G_LAST_ANNUITY_AMOUNT, prior candidate G_ANNUITY_AMOUNT, then the formula.

For example, A = 1,200, R = 0.12, N = 3 gives an initial annuity of approximately 408.03. This is the seed, not a guarantee of the final schedule under actual dates and configuration.

##### 3. Grace, date progression and rate-segment selection

The private IS_CONTAIN_GRACE helper initializes the output flag to N and derives a period index as (payment index - 1) / ABS(payment period) + 1. An index <= 0 or period -1 returns OUT with flag X (the first condition concerns the original payment index). A nonintegral derived index greater than one returns PERIOD with flag X. Otherwise the helper scans IN_LIST(pattern), matching a numeric identifier or a hyphen-delimited interval and returning GRACE with flag Y on a match. A regex test on the whole pattern determines the range branch for each token. No match returns NOT; caught errors return ERR. The period-index expression is initialized before the executable block, so division by zero at initialization is not covered by that local handler. GET_GRACE_COUNT counts GRACE and PERIOD results from index 1 through payment count minus one. The final index is deliberately excluded from that count.

Initialize independent principal/interest indexes to zero and activate each at its respective first payment boundary. When the principal index is at most one, select the first rate segment; when the prior calculation date reaches or exceeds the current segment end and principal index is greater than one, advance the segment. Exit the simulation loop if the segment index exceeds the number of rate elements.

The active annuity code explicitly initializes T_OFFER_AMOUNT to NULL at segment entry before testing for a nonzero segment amount, so L_IS_OFFER_NOT_SPLITTED remains true in the supplied path. It then assigns the remaining overall principal to the current segment. Do not infer the split-offer behavior of GET_STANDART_SCHEDULE merely from the presence of similar variables.

##### 4. Period interest

For each applicable rate segment, add the relevant principal multiplied by the segment rate / 100 and the local GET_FACTOR. Rate overlap handling has four cases: both accrual endpoints within the rate interval, end only within, start only within, and a rate interval strictly inside the accrual period. The start comparison ends at END_DATE - 1, while the end comparison includes END_DATE. Terminal matches stop the scan; an absent match does not independently raise an error in this loop. The outer balance loop exits when L_IS_OFFER_NOT_SPLITTED is true.

The local GET_FACTOR constructs a distinct sorted set containing the calculation start/end dates and the boundaries of stop intervals that contain either endpoint. It creates adjacent segments using LEAD, excludes segments wholly contained in a configured stop interval, and sums GLBL_FAIZ.DAY_COUNT_BASIS_NEW over the remaining segments. It does not generally intersect every stop interval with the calculation window: a stop interval entirely inside the window can fail to contribute boundary points, and an interval containing an endpoint can contribute a boundary outside the original window. This is the actual helper, not a universal stop-period subtraction algorithm.

If interest is payable or this is the final overall iteration, round accumulated interest to two decimals and reset the accumulator. For an actual grace interval with P_CALC_INT_IN_GRACE = N, discard accumulated interest. Other skipped periods can retain the accumulated amount.

##### 5. Principal payment selection

When principal is eligible (helper result not GRACE, OUT or PERIOD), calculate principal according to this precedence:

| Branch | Principal amount |
|---|---|
| Mortgage Y, first iteration | GREATEST(chosen payment amount - mortgage first-period interest estimate, 0) |
| Rest-schedule row within P_REST_MAIN_PAY_MONTHS and positive P_REST_MAIN_PAY_AMOUNT | Fixed P_REST_MAIN_PAY_AMOUNT |
| Other eligible rows | GREATEST(chosen payment amount - payable interest, 0) |

Chosen payment amount is COALESCE(first matching special-date PAY_AMOUNT, saved annuity for current rate END_DATE, working annuity). The private GET_PAY_AMOUNT scans the special-date collection in its given order and returns the first exact-date match. It does not select the nearest date or sum duplicates.

For mortgage first-period handling, the special estimate uses the current principal plus NVL(P_OVD_MAIN_AMOUNT,0), the relevant rate and GET_FACTOR from the first day of the preceding calendar month to the first day of the current calculation month. The emitted INT_AMOUNT still follows the ordinary accrual accumulator; the mortgage estimate is used to derive principal.

##### 6. Maturity and explicit annuity exhaustion

At the last overall iteration, force calculation date to P_END_DATE and principal payment to all remaining principal, with principal grace flag N. The source also contains a segment-final payoff branch conditioned on split-offer mode, which is not reached under the current initialization described above.

When P_ANNUITY_AMOUNT is supplied and the proposed payment exhausts remaining principal, cap principal at the remaining amount, set early-exit flag and clear principal grace. That branch adds remaining principal × T_INT_RATIO × GET_FACTOR to the interest accumulator without /100; it does not reassign the already-calculated payable interest in that branch. This is the literal source behavior, not a corrected formula.

Set the current payment date, generate the next date from the original schedule start through ADD_MONTHS_FOR_LOAN and apply working-day adjustment under the configured conditions. Reduce the remaining overall and segment amounts. If overall remaining amount becomes negative, the implementation negates the entire principal payment rather than clamping or recalculating the remaining balance. These edge branches should be evaluated in runtime acceptance tests; no code changes are made here.

##### 7. Buffer schedule rows and calculate the difference

Append each simulated SCHEDULE_RT to a local collection; include principal, date, interest, remaining balance, combined amount and grace flags. The temporary DOC_NO field describes the iteration and working annuity. Do not pipe these rows during intermediate retries.

At the end of a simulation, STABILIZE_ANNUITY calculates D = ROUND(last principal payment + last interest payment - working annuity, 2). Construct a candidate:

`Candidate = GREATEST(ROUND(working annuity + D / G_PAY_MAIN_MONTHS, 2), 0)`

A positive D records a lower candidate bound; a negative D records an upper candidate bound. Depending on which bounds exist and whether the candidate crosses the opposite bound, use the proposed candidate or a rounded midpoint. Clamp the updated annuity between zero and NVL(P_MAX_ANNUITY_AMOUNT,10000000000). This adjustment follows the source's bracket/midpoint logic; it is not a pure closed-form solver or unconditional bisection. The initial formula/explicit amount is not subject to that clamp before the first simulation.

##### 8. Acceptance, retry and per-segment annuities

The acceptance branches are evaluated in this order:

| Condition | Diagnostic prefix / behavior |
|---|---|
| D within previous D ± 0.01 | DA=LD |
| Explicit annuity supplied | Setted Annuity |
| D between -0.01 and 0.01 | Diff between -0.01 and 0.01 |
| Iteration count reaches current limit | Calc iteration ended, unless zero limit is expanded to 333 |
| Both rest inputs positive | Rest Schedule |

A limit-based or repeated-difference exit does not prove an exactly equal final installment. When an acceptance prefix is set, assign the adjusted annuity to the global candidate. In P_OWN_ANNUITY = Y mode, if the tracked segment end differs from P_END_DATE, store the annuity under that segment-end key and jump back to reset the global bounds before re-simulating. Keys are VARCHAR2(20) with implicit date conversion.

Without acceptance, increment iteration count, save D and the updated annuity, and retry through the GOTO label. When upper and lower candidate bounds differ by exactly 0.01, retain the bound with smaller absolute recorded difference as G_LAST_ANNUITY_AMOUNT.

Only the buffered rows of the accepted simulation are piped. Their DOC_NO contains acceptance diagnostics, iteration, simulated annuity and difference. The rows are not recomputed after the final STABILIZE_ANNUITY call unless a retry occurs.

##### 9. Illustrative simple schedule

Assume principal 1,200, three equal monthly day-count fractions, 12% annual rate, no grace, no special payments or overrides and a simulated annuity of 408.03.

| Period | Interest | Principal | Combined | Remaining principal |
|---|---:|---:|---:|---:|
| 1 | 12.00 | 396.03 | 408.03 | 803.97 |
| 2 | 8.04 | 399.99 | 408.03 | 403.98 |
| 3 | 4.04 | 403.98 | 408.02 | 0.00 |

The final combined amount differs by one cent because the last principal is forced to the remaining balance. This example assumes the stated period count and fractions; it does not constitute an Oracle execution test.

##### 10. Transaction and validation boundaries

The inner simulation block catches WHEN OTHERS and calls R with SQLERRM and DBMS_UTILITY.FORMAT_ERROR_BACKTRACE. Initial rate collection processing is outside that block. There is no direct DML, COMMIT or ROLLBACK. The algorithm relies on consistent dates, nonempty rate intervals, valid payment periodicities and nonzero relevant denominators. The iteration limit is a retry policy, not a guarantee that all supplied configurations produce a valid schedule.

**Source reference:** Body lines 10190–10836; shared private helper lines 9733–9805.

**Signature**

```sql
function get_annuity_schedule(p_begin_date      date,
                                p_main_pymt_date  date,
                                p_int_pymt_date   date,
                                p_pymt_day        number default null,
                                p_end_date        date,
                                p_offer_amount    number,
                                p_ovd_main_amount number default 0,
                                p_int_calc_type   varchar2,
                                p_main_grace_period varchar2 default null,
                                p_int_grace_period  varchar2 default null,
                                p_annuity_amount     number default null,
                                p_max_annuity_amount number default null,
                                p_remain_int_amount  number default 0,
                                p_work_days         varchar2 default 'Y',
                                p_own_annuity       varchar2 default 'N',
                                p_calc_int_in_grace varchar2 default 'Y',
                                p_is_mortgage       varchar2 default 'N',
                                p_max_iteration number default null,
                                p_rest_main_pay_amount number default null,
                                p_rest_main_pay_months number default null,
                                p_loan_flow_rate_tab LOAN_FLOW_RATE_TAB default null,
                                p_loan_stop_rate_tab LOAN_STOP_RATE_TAB default null,
                                p_special_dates      loan_special_dates_tab default null)
    return SCHEDULE_TT
    pipelined;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_begin_date` | IN | Initial interest-accrual start date |
| `p_main_pymt_date` | IN | First principal-payment boundary |
| `p_int_pymt_date` | IN | First interest-payment boundary |
| `p_pymt_day` | IN | Optional preferred payment day |
| `p_end_date` | IN | Final maturity boundary |
| `p_offer_amount` | IN | Initial principal amount |
| `p_ovd_main_amount` | IN | Overdue principal added to mortgage first-period principal basis |
| `p_int_calc_type` | IN | Day-count convention |
| `p_main_grace_period` | IN | Principal grace pattern |
| `p_int_grace_period` | IN | Interest grace pattern |
| `p_annuity_amount` | IN | Explicit annuity overrides calculated seed and enables exhaustion branch |
| `p_max_annuity_amount` | IN | Upper bound used in stabilization; not an initial-payment clamp |
| `p_remain_int_amount` | IN | Initial interest accumulator |
| `p_work_days` | IN | Y enables working-day date adjustment |
| `p_own_annuity` | IN | Y enables segment-specific saved annuities and re-simulation |
| `p_calc_int_in_grace` | IN | N clears accumulator on actual interest grace periods |
| `p_is_mortgage` | IN | Y selects mortgage first-period principal calculation and initially sets iteration limit zero |
| `p_max_iteration` | IN | Optional retry limit; complex configurations default to 333 |
| `p_rest_main_pay_amount` | IN | Fixed principal payment for rest-schedule rows; also reduces formula principal when both rest inputs positive |
| `p_rest_main_pay_months` | IN | Number of initial global iterations eligible for fixed rest principal |
| `p_loan_flow_rate_tab` | IN | Required in practice: populated rate and periodicity collection |
| `p_loan_stop_rate_tab` | IN | Stop intervals used in local day-count factor |
| `p_special_dates` | IN | Exact-date payment overrides evaluated before saved/working annuity |

**Returns:** Pipelined SCHEDULE_TT from the accepted simulation, including diagnostic DOC_NO, amounts, date, remaining principal and grace flags.

**Dependencies:** GLBL_FAIZ.DAY_COUNT_BASIS_NEW, NEXT_WORKING_DATE, ITE, IN_LIST, DBMS_UTILITY, SCHEDULE_RT; [get_Plan_Month_Count](#get-plan-month-count), [add_months_for_loan](#add-months-for-loan), [get_standart_schedule](#get-standart-schedule). See [Dependency register](dependencies.md).

**Errors:** Inner simulation exceptions invoke R with error backtrace; initial collection/seed initialization and dependent failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-payment-schedules-and-dates)

---

<a id="domain-interest-penalties-and-rates"></a>
## Interest, penalties and rates

**Responsibility:** Calculates or retrieves interest, penalty bases, rates, and recognition information.

[↑ API Index](#api-index)

### Procedures

<a id="get-interest-calc-info"></a>
#### get_interest_calc_info

**Type:** Procedure

**Description**

Returns the numerator and denominator used by downstream interest accrual calculations. It implements configuration-dependent date arithmetic, including a specific month-end adjustment for 30-day month conventions, without calculating or posting a monetary accrual.

##### 1. Preconditions and convention lookup

P_PYMT_DAY must not be NULL. For a transaction date later than the last calculation date, the procedure reads exactly one LOAN_INT_CALC_TYPES_PR row matching UPPER(P_INT_CALC_TYPE), P_RATE_TYPE and P_INT_RATE_PERIODICITY. Lookup failures invoke R. Only the calculation-type input is uppercased.

##### 2. Annual denominator

If the configured YEAR_DAY_COUNT is ACT, the procedure finds the last day of the transaction date's year and converts its day-of-year (DDD) to a number. Under the usual Gregorian calendar this produces 365 or 366. Otherwise the configured value is converted to NUMBER directly. There is no independent check that the denominator is positive.

##### 3. Calculation day count

If MONTH_DAY_COUNT is not '30', the base day count is P_TRN_DATE minus P_LAST_CALC_DATE.

For MONTH_DAY_COUNT = '30', the working last calculation date is moved to the later of itself and the last day of its month when its day-of-month equals 30. The base day count is then the transaction date minus that adjusted date.

The procedure also adjusts the count around the transaction month's end:

| Transaction date | Additional days |
|---|---|
| Day immediately before month-end | GREATEST(payment day - day number of month-end, 0) |
| Month-end | 30 - day number of transaction date - GREATEST(payment day - day number of transaction date, 0) |
| Other dates | 0 |

The final calculation-day count is GREATEST(NVL(base days,0) + NVL(additional days,0),0). The algorithm should not be generalized to every 30/360 market convention; these are the specific implemented rules.

##### 4. Same-day and reversed intervals

If the transaction date equals the last calculation date, the lookup is skipped: the calculation-day output is zero and the year-day output remains NULL. A transaction date earlier than the last calculation date invokes R. NULL date inputs do not satisfy either comparison and likewise leave the default outputs (subject to the payment-day validation).

##### 5. Illustrative calculations

For an actual-day convention with a fixed denominator of 365, dates 10 June and 13 June yield 3 calculation days and denominator 365.

For a configured 30-day month in a 31-day month, a last calculation date of 30 January and a transaction date of 1 February move the working last date to 31 January, yielding one calculation day (assuming midnight dates). These examples illustrate the implemented arithmetic, not an Oracle test execution.

##### 6. Dependencies and transaction effects

Reads LOAN_INT_CALC_TYPES_PR and uses Oracle date functions. No direct DML, COMMIT or ROLLBACK. Supporting callers such as DO_INT_CALCULATION consume the OUT parameters for accrual calculations.

**Source reference:** supplied LOAN_API Body, lines 1374–1450; Specification, lines 115–122.

**Signature**

```sql
procedure get_interest_calc_info(p_last_calc_date       in date,
                                   p_pymt_day             in number,
                                   p_trn_date             in date,
                                   p_int_calc_type        in varchar2,
                                   p_rate_type            in varchar2,
                                   p_int_rate_periodicity in varchar2,
                                   p_calc_day_count       out number,
                                   p_year_day_count       out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_last_calc_date` | IN | Previous calculation date |
| `p_pymt_day` | IN | Payment day of month used in month-end adjustment; required |
| `p_trn_date` | IN | Transaction/calculation date |
| `p_int_calc_type` | IN | Configured interest calculation convention |
| `p_rate_type` | IN | Rate type used to select convention configuration |
| `p_int_rate_periodicity` | IN | Rate periodicity used to select convention configuration |
| `p_calc_day_count` | OUT | Calculated nonnegative day count |
| `p_year_day_count` | OUT | Configured annual denominator; NULL if no forward interval |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="loan-int-diff-operation"></a>
#### loan_int_diff_operation

**Type:** Procedure

**Description**

Manages sub-cent interest accrual residuals and small payment-date differences, and maintains the corresponding history records. The INS mode returns an adjusted accrual amount, while OPEN and CLOSE manage the lifecycle of existing residual records. This procedure does not itself post accounting journals.

##### 1. Configuration and required inputs

The minimum eligible plan correction is fixed at 0.01. The maximum is obtained from GET_GL_VALUE('MAX_INT_DIFF_CORR_AMOUNT') and converted by GLBL.TO_NUMBER# during local-variable initialization, before the executable body. This lookup occurs even for OPEN and CLOSE.

P_TX_FID, P_DOC_NO, P_ACC_TYPE, P_SOURCE_ACC_TYPE and P_EOD_SOD must not be NULL. The method requires a non-NULL EOD/SOD marker but does not independently restrict it to E/S. Accepted transaction-mode codes are exactly INS, OPEN and CLOSE.

##### 2. INS: replace same-date calculation and collect residuals

Delete existing LOAN_INT_CALCULATION_DIFF_HISTORY rows matching transaction date, document, accrual account type, source account type and EOD/SOD phase. The deletion is not restricted to the current transaction FID or open rows. Then sum RESIDUAL_AMOUNT from all remaining open rows (CLOSE_TX_FID IS NULL) for the document, accrual type and source type. The sum is not filtered by transaction date or EOD/SOD phase and defaults to zero.

Let A = original amount, T = TRUNC(A,2), R = A - T and S = sum of prior open residuals. Initialize the adjusted amount to T and the new residual to R. The following settlement branch is entered when TRUNC(S + R,2) > 0 or P_PAYMENT_DATE is not NULL.

##### 3. Ordinary day: carry fractions into later accruals

When the settlement branch is entered and no payment date is supplied:

- Adjusted accrual = T + TRUNC(S + R,2).
- New residual = S + R - TRUNC(S + R,2).

For example, A = 10.007 and S = 0.006 gives T = 10.00, total residual 0.013, adjusted accrual 10.01 and remaining residual 0.003. If the combined residual is below 0.01 and no payment date exists, the branch is skipped: the new row retains only its own residual and earlier rows remain open.

##### 4. Payment-date settlement and plan correction

With a non-NULL P_PAYMENT_DATE, add ROUND(S + R,2) to T and set the new residual to zero. The procedure checks only whether the date is non-NULL; it does not compare it to P_TRN_DATE.

When the source account type is MAIN or NPL_MAIN and the planned interest amount is positive, calculate:

`Difference = NVL(P_PLAN_INT_AMOUNT,0) - (NVL(P_INT_AMOUNT,0) + NVL(adjusted accrual,0))`

If ABS(difference) lies inclusively between 0.01 and the configured maximum, add the difference to the adjusted accrual and clamp the result to at least zero. Larger differences, or differences below one cent, do not adjust the amount. The computed difference is still retained for the history insert.

For example, with current accumulated interest 90.00, adjusted accrual 9.98, plan interest 100.00 and configured maximum 0.05, the difference is 0.02 and the resulting accrual is 10.00. With a maximum of 0.01, the same 0.02 difference is not applied. These are illustrative examples.

##### 5. Residual closure and history insert

After either settlement path, recursively call this procedure in CLOSE mode with operation type INT_DIFF_OPERATION and the same transaction FID. This marks all currently open history rows for the document/account/source combination as closed.

The subsequent validation rejects negative original, residual, calculated, summed residual, planned interest or current interest amounts through R. Because deletion and possible closure occur earlier, the surrounding transaction must handle failures atomically.

Insert a history record if NVL(original,0) + NVL(residual,0) + NVL(adjusted accrual,0) is nonzero. Store the original, separately truncated, residual and calculated amounts together with operation, transaction and account context, payment date, plan amount, accumulated interest and difference. For a payment-date row CLOSE_TX_FID is set to the literal 1, not the current FID; otherwise it is NULL.

##### 6. OPEN and CLOSE modes

| Mode | Rows affected | Update |
|---|---|---|
| OPEN | All rows whose CLOSE_TX_FID equals P_TX_FID | Set CLOSE_TX_FID to NULL; replace OPER_TYPE |
| CLOSE | Open rows matching DOC_NO, ACC_TYPE and SOURCE_ACC_TYPE | Set CLOSE_TX_FID to P_TX_FID; replace OPER_TYPE |

OPEN does not additionally filter document, account, date or phase. CLOSE does not restrict date or phase. Neither branch calculates a monetary accrual; both return zero through P_CALC_AMOUNT, since the local calculation amount starts at zero.

##### 7. Output and transaction boundary

P_CALC_AMOUNT is an OUT parameter set to NVL(local adjusted amount,0), not the plan difference itself. INS performs DELETE, potentially UPDATE through recursive CLOSE, and INSERT; OPEN/CLOSE perform UPDATE. There is no explicit COMMIT, ROLLBACK or local exception handler. Journal posting and transaction completion are handled by callers such as DO_INT_CALCULATION.

**Source reference:** supplied Body lines 2573–2725; Specification lines 201–213.

**Signature**

```sql
procedure loan_int_diff_operation(p_trn_date        in date,
                                    p_oper_type       in varchar2,
                                    p_trn_type        in varchar2,
                                    p_doc_no          in varchar2,
                                    p_acc_type        in varchar2,
                                    p_source_acc_type in varchar2,
                                    p_tx_fid          number,
                                    p_original_amount in number,
                                    p_eod_sod         in varchar2,
                                    p_payment_date    in date,
                                    p_plan_int_amount in number,
                                    p_int_amount      in number,
                                    p_calc_amount     out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_trn_date` | IN | Calculation transaction date; participates in the INS replacement key |
| `p_oper_type` | IN | Operation label stored in inserted or updated history |
| `p_trn_type` | IN | INS, OPEN or CLOSE |
| `p_doc_no` | IN | Loan document identifier; required |
| `p_acc_type` | IN | Accrual account type; required |
| `p_source_acc_type` | IN | Source account type used for grouping residuals; required |
| `p_tx_fid` | IN | Transaction FID used for history and closure/reopening; required |
| `p_original_amount` | IN | Unrounded original accrual amount |
| `p_eod_sod` | IN | Non-NULL processing phase; part of same-date replacement key |
| `p_payment_date` | IN | Non-NULL value activates payment-date residual settlement |
| `p_plan_int_amount` | IN | Planned interest used for limited MAIN/NPL_MAIN correction |
| `p_int_amount` | IN | Existing accumulated interest included in the plan comparison |
| `p_calc_amount` | OUT | Adjusted accrual for INS; zero for OPEN/CLOSE |

**Dependencies:** GLBL.TO_NUMBER#, LOAN_INT_CALCULATION_DIFF_HISTORY; [get_gl_value](#get-gl-value), [do_int_calculation](#do-int-calculation). See [Dependency register](dependencies.md).

**Errors:** Missing required inputs, invalid mode or negative amounts invoke R; configuration and DML errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="do-int-calculation"></a>
#### do_int_calculation

**Type:** Procedure

**Description**

The `do_int_calculation` procedure performs interest and penalty accrual calculations for eligible loan contracts during End of Day (EOD) or Start of Day (SOD) processing. It is responsible for identifying the loans that require calculation, determining the applicable interest rates and calculation periods, retrieving the relevant account balances, applying contract-specific calculation rules, and generating the corresponding accounting entries.

The procedure supports both batch processing across a specified branch range and individual loan processing using a document number. It also manages calculation dates, loan operation history, payment-plan controls, and error handling.

Unlike a simple interest calculation based on a fixed principal and interest rate, this procedure applies multiple calculation mechanisms depending on the loan's configuration, account type, repayment schedule, interest calculation method, working-day calendar, and active calculation restrictions.

##### 1. Loan Selection and Eligibility

The calculation process begins by calling the private `prepare_loans_for_int_calc`. Its active implementation deletes and rebuilds `LOAN_INT_CALC_STOP_FOR_GRACE` for the requested document/branch scope. It selects active loans with non-NULL interest grace periods and `CALC_INT_IN_GRACE = 'N'`, grouping interest-plan rows by document and date, and creates INT suspension intervals from the prior plan date (default P_DATE) through the current plan date minus one day when the grouped grace flag is Y. The payment-date-list preparation block is commented out. The caller commits immediately after this preparation, before the per-loan transaction loop.

After this preparation step, the procedure retrieves eligible loan contracts from `KRD_TEKLIF_DETAY` and their corresponding product configurations from `PKRD_TURKOD_PR`.

A loan is selected for calculation only when the following conditions are satisfied:

- The loan is active and has not been closed (`KDATE IS NULL`).
- The loan is not configured for tranche-based processing (`WITH_TRANCHE_INFO_YN = 'N'`).
- The product code is not `50001`, which is explicitly excluded from this calculation process.
- The sum `NVL(FAIZ_ORAN,0) + NVL(GEC_F_ORAN,0)` is nonzero. This is a sum test, rather than two independent nonzero tests.
- Interest calculation (`IS_INT_CALC`) or penalty calculation (`IS_PEN_CALC`) is enabled.
- The loan's `LAST_CALC_ACCESS_DATE` is earlier than the requested processing date.
- The loan belongs to the inclusive specified branch range. The public upper-bound default is 999999999, but an explicitly NULL upper bound becomes 999999 in the cursor; a NULL lower bound becomes zero.
- If `p_doc_no` is provided, the loan document number matches the supplied value.
- The loan does not have an applicable exclusion record in `EOD_PROGRAMS_EXCEPTION` for the `LI` operation.

For calculation-date selection, a missing `LAST_INT_CALC_DATE` or `LAST_CALC_ACCESS_DATE` is initially treated as the day preceding the processing date.

Before starting the calculation, the procedure validates several important configuration parameters, including the existence of the loan product, non-NULL interest and penalty calculation flags, non-working-day settings 1 or 2 (default 1), and a configured maximum penalty amount that is not exactly zero.

The current implementation also rejects loans configured with `IS_GRACE_APPLIED_IN_TRS_ACC = 'N'` or `PLAN_INT_POSTING_TYPE = 'ON_DUE_DAY'`.

These validations prevent the calculation from proceeding with unsupported or incomplete configurations.

##### 2. Calculation Period and Date Determination

The procedure determines the applicable calculation dates using `LOAN_API.GET_INTEREST_CALC_DATES`.

The function receives the loan's last calculation-access date, the EOD/SOD processing mode, and the global `INT_CALC_AT` configuration.

The returned collection of dates is processed sequentially for each eligible account. The date helper uses GLBL.GETSYSDATE internally, whereas this procedure uses P_DATE for its selection and several other calculations. Callers should not assume arbitrary historical P_DATE values replace the logical date throughout the workflow. See [get_interest_calc_dates](#get-interest-calc-dates) and [get_interest_calc_info](#get-interest-calc-info).

The procedure also determines the previous and next working days using `GLBL_TARIH`. These dates are particularly important when processing weekends, public holidays, and other non-working periods.

Depending on the configured processing phase, a single execution may calculate accruals covering multiple calendar days rather than exactly one day.

The number of days since the last calculation-access date is checked against the global configuration parameter `MAX_NON_CALC_DAYS_COUNT`.

If the unprocessed period exceeds this limit, the procedure raises an error instead of continuing the calculation.

For each calculation date, `LOAN_API.GET_INTEREST_CALC_INFO` determines the applicable day count and annual calculation denominator using the previous calculation date, current calculation date, interest calculation type, rate type, and rate periodicity.

These values are used in the financial formulas applied throughout the procedure.

##### 3. Account Selection and Calculation Balance

For each eligible loan, the procedure identifies the accounting accounts that participate in interest or penalty calculations.

Account information is retrieved using `CS_ACCOUNT`, `GL_SEGMENT_DEFINE`, `LOAN_INT_CALC_PARAMETERS`, and `LOAN_ACC_TYPES_PR`.

`LOAN_INT_CALC_PARAMETERS` defines the relationship between the accrual account, source account, counter-account type, rate type, and virtual-calculation configuration.

The procedure distinguishes between the account receiving the calculated accrual and the source account whose balance is used as the calculation basis.

Account balances are determined from the net debit and credit amounts:

`ABS(NVL(DAILY_CREDIT, 0) - NVL(DAILY_DEBIT, 0) + NVL(CREDIT, 0) - NVL(DEBIT, 0))`

For regular interest calculations, the corresponding source account balance is used as the initial calculation basis.

For penalty calculations, the balance is processed through `LOAN_API.GET_AMOUNT_FOR_PEN_CALC`.

This function receives the overdue balance and additional parameters controlling whether interest amounts are included in the penalty basis, whether eligible committed guarantee amounts are excluded, the minimum overdue principal threshold, and the loan maturity date.

Consequently, the amount used for penalty calculation may differ from the original overdue account balance.

The procedure also identifies the required accounting counter-account through `LOAN_API.GET_GL_ACC_FROM_MATRIX`.

If a required account classification or counter-account cannot be determined, the loan calculation is interrupted with an error.

##### 4. Interest Rate Determination

The applicable interest rate is determined separately for each calculation account and calculation date.

For standard interest calculations (`INT`), the procedure initially uses the contractual interest rate stored in `KRD_TEKLIF_DETAY.FAIZ_ORAN`.

For penalty calculations (`PEN`), the contractual penalty rate stored in `KRD_TEKLIF_DETAY.GEC_F_ORAN` is used.

These initial rates are applied when `INT_CALC_METHOD = 'BY_RATIO'` and the corresponding interest or penalty calculation flag is enabled. The active source tests INT_CALC_METHOD for both rate types, although PEN_CALC_METHOD is also fetched into the loan record. This is the implemented predicate.

Otherwise, the initial rate is zero.

The effective rate may subsequently be modified by variable-rate configurations, interest calculation suspension periods, or grace-period restrictions.

**Variable Interest Rates**

When the loan has `FLOW_RATE = 'Y'`, the procedure retrieves the applicable rate from `LOAN_FLOW_RATIO_INFO`.

For regular interest, the `INT_RATIO` field is used. For penalty calculations, the `PEN_INT_RATIO` field is used.

The selected rate record must cover the relevant calculation date. For this lookup, the date is limited to the loan maturity date when the processing date exceeds maturity.

If no matching rate record exists or multiple records match the same calculation date, the procedure raises an error.

This mechanism enables different interest or penalty rates to be applied during different periods of the same loan contract.

**Interest Calculation Suspension**

Before calculating the daily accrual, the procedure checks `LOAN_STOP_RATIO_INFO` for an applicable interest or penalty calculation suspension.

The suspension may apply to an individual rate type or to all rate types.

If an active suspension exists and `CALC_INT_IN_STOP = 'N'`, the effective interest rate is set to zero.

The procedure also compares the suspension calculation flag against the account's virtual-calculation configuration. When these values do not match, the effective rate is set to zero.

Account selection additionally considers whether a suspension begins during the EOD/SOD processing interval.

This allows the calculation process to distinguish between ordinary and virtual accrual configurations when suspension operations are involved.

**Grace Period Restrictions**

When `CALC_INT_IN_GRACE = 'N'`, the procedure checks `LOAN_INT_CALC_STOP_FOR_GRACE`.

If a matching record exists for the loan, rate type, and calculation date, the effective rate is set to zero.

As a result, interest or penalty accrual is suppressed for the configured grace-period interval.

##### 5. Standard Interest Calculation

The standard accrual calculation is based on the applicable account balance, effective interest rate, number of calculation days, and annual day-count denominator.

The formula implemented in the procedure is:

**Interest Amount = Calculation Balance × (Interest Rate / 100) × Calculation Days / Year-Day Basis**

Where:

- **Calculation Balance:** The applicable source account balance, including any adjustments required by the calculation logic.
- **Interest Rate:** The effective contractual or variable interest rate after applying suspension and grace-period restrictions.
- **Calculation Days:** The number of days returned by `GET_INTEREST_CALC_INFO`.
- **Year-Day Basis:** The annual calculation denominator returned by `GET_INTEREST_CALC_INFO`.

The day-count values depend on the configured calculation type and periodicity. The exact convention, such as a 360-day or 365-day denominator, is determined by the supporting function rather than being hardcoded in this procedure.

For example, assuming a calculation balance of 100,000, an annual interest rate of 12%, a 365-day denominator, and a three-day calculation period:

`Interest = 100,000 × (12 / 100) × (3 / 365) = 98.63`

This example illustrates the standard formula. The actual calculated amount may differ depending on the account group, payment-plan adjustments, effective interest rate, and calculation-day rules.

##### 6. Account-Specific Calculation Rules

The procedure applies different calculation rules based on the account group defined in `LOAN_ACC_TYPES_PR`.

**Regular Interest — INT**

For accounts belonging to the `INT` group, the procedure checks the loan repayment schedule in `LOAN_PAYMENT_PLAN`.

It retrieves outstanding scheduled principal and interest amounts using the difference between `PAYMENT_AMOUNT` and `PAID_AMOUNT`.

The calculation considers only open payment-plan records and applies date conditions to identify the relevant scheduled obligations.

The principal condition is `GREATEST(plan_date, TRUNC(processing_date,'MM')) = calculation_date`. Outstanding principal matching this condition is deducted from the working calculation balance. The interest plan rows used for the difference operation have PLAN_DATE = calculation_date + 1.

The adjusted balance is subsequently used to calculate the daily interest amount.

The procedure also determines the relevant interest payment date and scheduled interest amount. These values are later supplied to the interest difference-handling operation.

This mechanism allows scheduled principal obligations to affect the interest calculation basis on the corresponding dates.

**Overdue Interest — OVD_INT**

For overdue interest accounts, the procedure calculates interest using the applicable overdue source balance and effective rate.

Additional calculations may be required when the processing period contains non-working days.

The procedure identifies the previous working days and checks whether the EOD/SOD processing interval contains a calendar-day gap.

When the applicable conditions are satisfied, it searches `LOAN_PAYMENT_PLAN` for qualifying outstanding scheduled amounts that entered overdue processing during the relevant interval.

Additional interest is calculated using the outstanding scheduled amounts, effective rate, and the day-count fraction returned by `GLBL_FAIZ.DAY_COUNT_BASIS_NEW`.

The resulting additional amount is added to the standard calculated interest.

**Transit Interest — INT_TRS**

Transit interest follows a similar calculation mechanism to overdue interest.

The main difference is that the procedure uses the payment-plan transit date instead of the overdue date when identifying the relevant obligations.

When a non-working-day gap is detected, qualifying scheduled amounts are identified and the corresponding additional interest is calculated.

The additional amount is included in the total transit interest accrual.

**Penalty Calculation — PEN**

Penalty calculation uses the eligible overdue balance determined by `GET_AMOUNT_FOR_PEN_CALC`.

The procedure first determines the applicable penalty rate and calculation-day count.

If `PEN_MAX_CALC_PERIOD_DAYS` is configured, it retrieves the relevant overdue date using `LOAN_API.GET_OVD_DATE`.

The elapsed overdue period is used to determine how many penalty-calculation days remain available.

The number of days used in the current calculation is restricted to the remaining permitted period and cannot exceed the originally determined calculation-day count.

The penalty amount is then calculated using the standard rate-based formula.

For positive penalty amounts, the product-level minimum and maximum calculation amounts are applied:

- If the calculated penalty is below `PEN_CALC_MIN_AMOUNT`, the amount is increased to the configured minimum.
- If `PEN_CALC_MAX_AMOUNT` is configured and the calculated penalty exceeds it, the amount is reduced to the configured maximum.

These adjustments are applied to the current calculated penalty amount.

For other supported account groups, the procedure applies the standard balance-based accrual calculation.

##### 7. Interest Difference and Precision Handling

After calculating the amount for an individual date, the procedure calls `LOAN_API.LOAN_INT_DIFF_OPERATION`.

The purpose of this step is to process interest calculation differences associated with the calculated amount.

The procedure supplies the original calculated amount, processing date, loan document number, account types, existing accrual account amount, payment date, scheduled interest amount, and EOD/SOD mode.

The adjusted accrual is returned through the `OUT` parameter `P_CALC_AMOUNT`. The original amount is passed separately as an `IN` parameter; see [loan_int_diff_operation](#loan-int-diff-operation) for residual settlement and plan-correction rules.

The accompanying code comment identifies this step as handling truncated amounts. The call is in INS mode with P_TX_FID = 0; the journal transaction FID is generated later if accumulated entries exist. The returned daily amount is also added to the working accrual-account balance for subsequent calculations.

The exact precision, rounding, and difference-management rules are implemented in the supporting function.

After this operation, the returned amount is added to the working account amount.

Only positive daily accrual amounts are added to the accumulated amount prepared for accounting posting.

##### 8. Accrual Accumulation and Calculation Details

The procedure accumulates the calculated accruals separately for each applicable account.

For every positive daily amount, the following information is updated:

- Total calculated accrual amount.
- Total applicable calculation days.
- Latest interest calculation date.

The procedure also records detailed calculation information using the loan API additional-data mechanism.

The recorded information includes the account type, calculation date, day count, calculation balance, calculated amount, effective interest rate, account identifier, and original account reference.

These details are organized into calculation groups, allowing the operation to retain information about the individual accrual components.

The EOD/SOD processing phase is also recorded in the additional information.

This metadata provides context for reviewing the calculation and identifying the values used during processing.

##### 9. Accounting Entry Generation

After completing the calculation dates for an account, the procedure checks the accumulated interest or penalty amount.

If the amount is positive, it prepares accounting entries using `LOAN_API.G_ENTRIES_LIST_REC`.

A debit entry is created for the corresponding accrual account.

The debit entry contains the branch identifier, account number, account subnumber, amount, and transaction description.

A matching credit entry is prepared using the counter-account determined from the accounting matrix.

The credit account subnumber is formed using `9000 + CURRENCY_ID`.

Additional credit-side accounting segment information includes the product identifier, period identifier, and customer type.

Transaction descriptions are generated through `LOAN_REPORT_API.GET_LOAN_MESSAGE`.

The debit and credit amounts are equal for each prepared accounting entry pair.

All prepared entries are collected in an accounting-entry list.

After the loan's eligible accounts have been processed, the entries are posted using `LOAN_API.DO_JOURNAL_ENTRY`.

The posting operation uses a transaction identifier obtained from `TRN_BROKER.GET_ID`, the configured transaction caller, transaction type `POST`, and EOD posting flag `Y`.

Accounting posting is performed only when the entry collection contains at least one calculated accrual.

##### 10. Calculation State and Loan History

After processing the account calculations, the procedure prepares updates to the loan's calculation-related fields.

The affected fields include:

- `CALC_INT_IN_STOP`
- `LAST_CALC_ACCESS_DATE`
- `LAST_INT_CALC_DATE`

`LAST_CALC_ACCESS_DATE` is updated using the final processed calculation date.

`LAST_INT_CALC_DATE` is prepared for updating when accounting entries have been generated.

`CALC_INT_IN_STOP` is included in the recorded column changes using its original and final working values.

The changes are finalized through `LOAN_API.FINALIZE_ADDTIONAL_PROCESS`.

If accounting entries exist, the procedure posts them and registers the operation through `LOAN_API.CREATE_LOAN_HISTORY`.

The history operation records the loan document number, business date, transaction identifier, operation type `INT_CALCULATION`, and transaction type `I`.

If no accounting entries are generated, the procedure clears the additional-data state without executing the accounting posting or history creation branch.

##### 11. Payment Plan Control

After the calculation and accounting operations, the procedure calls `GAIA.LOAN_API.DO_PLAN_CONTROL`.

The control date depends on the processing mode.

For the exact input P_EOD_SOD = 'S', the requested processing date is supplied. The CASE uses the original parameter, whereas the calculation-date helper receives its uppercased local value.

For EOD processing, the control date is the earlier of the next working day and the first calendar day of the following month.

This step connects the interest calculation process with the loan payment-plan control mechanism.

The supporting [do_plan_control](#do-plan-control) checks exemptions and raises a returned plan diagnostic; it does not itself modify a plan.

##### 12. Error Handling and Transaction Control

The procedure handles errors separately for each loan contract.

Before processing a contract, it removes the corresponding previous batch-error record using `GNI_UTILITY.DELETE_BATCH_ERROR`.

If an error occurs during calculation or posting, the exception handler executes a rollback and records the error through `GNI_UTILITY.LOG_BATCH_ERROR`.

The error record includes the transaction identifier, business date, operation type, branch parameter, loan document number, and Oracle error message.

The exception is handled inside the loan-processing loop, allowing further processing if the error logger returns normally. Earlier committed preparation and successful contracts survive a later rollback. The local transaction FID is not reset at the start of each loan, so failures before new FID allocation may be logged with NULL or a previous FID.

Successful loan processing is followed by a commit.

Errors may occur because of missing product configurations, invalid calculation parameters, unavailable accounting mappings, missing variable-rate records, overlapping configuration periods, excessive unprocessed days, invalid rates, or errors raised by dependent operations.

After completing the batch, the procedure calls `GNI_UTILITY.HAS_BATCH_ERROR` to check the recorded error state.

This approach supports contract-level error isolation during batch interest calculation.

##### 13. Business Logic Summary

The overall calculation process follows these stages:

1. Prepare loans for the selected EOD/SOD processing phase.
2. Select eligible contracts based on status, product configuration, branch, and processing date.
3. Validate calculation settings and required prerequisites.
4. Generate the applicable interest calculation dates.
5. Identify accrual accounts, source balances, and counter-accounts.
6. Determine the effective interest or penalty rate for each date.
7. Apply suspension, variable-rate, and grace-period restrictions.
8. Calculate accruals according to the applicable account group and day-count rules.
9. Apply payment-plan adjustments, overdue/transit handling, and penalty restrictions.
10. Process interest calculation differences and accumulate positive accrual amounts.
11. Prepare and post the corresponding debit and credit accounting entries.
12. Update loan calculation metadata and create operation history where applicable.
13. Execute payment-plan control and commit successful contract processing.
14. Record failures and check the batch-error state.

**Important:** The procedure coordinates multiple supporting loan API operations. Its financial accuracy depends not only on the logic implemented directly in `do_int_calculation`, but also on the behavior of the date-calculation, balance-selection, interest-difference, accounting-posting, and payment-plan control functions it invokes.

**Source reference:** Body lines 7275–7960; private preparation lines 1275–1349; Specification lines 422–426.

**Signature**

```sql
procedure do_int_calculation(p_min_id  number default 0,
                               p_max_id  number default 999999999,
                               p_doc_no  in varchar2 default null,
                               p_eod_sod in varchar2 default 'E',
                               p_date    in date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch bound; NULL becomes zero; used by batch error utilities |
| `p_max_id` | IN | Inclusive upper branch bound; explicit NULL becomes 999999 in selection |
| `p_doc_no` | IN | Loan document identifier |
| `p_eod_sod` | IN | E/S processing phase; normalized for date generation, original value used in some branches |
| `p_date` | IN | Effective/processing date |

**Dependencies:** GLBL_TARIH, GLBL_FAIZ, GNI_UTILITY, TRN_BROKER, LOAN_REPORT_API, KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, CS_ACCOUNT, LOAN_INT_CALC_PARAMETERS, LOAN_FLOW_RATIO_INFO, LOAN_STOP_RATIO_INFO, LOAN_INT_CALC_STOP_FOR_GRACE, LOAN_PAYMENT_PLAN; [loan_int_diff_operation](#loan-int-diff-operation), [get_amount_for_pen_calc](#get-amount-for-pen-calc-1), [do_journal_entry](#do-journal-entry). See [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="do-commission-recognition"></a>
#### do_commission_recognition

**Type:** Procedure

**Description**

Recognizes scheduled loan commission as income at month-end. It first reconciles commission schedules against account balances, stages recognition candidates, requests accounting postings and updates the commission schedule.

##### 1. Processing date and reconciliation

Resolve the transaction caller for COM_RECOGNITION during local initialization. Require PDATE = GLBL_TARIH.AYSONU(PDATE). The configured calendar helper determines the applicable month-end date; it is not necessarily Oracle LAST_DAY.

For active contracts (KDATE IS NULL) with KR_KOM_PLAN_EH = Y, apply the optional P_DOC_NO filter and compare the sum of TAKSIT_TUTAR for commission schedule rows whose ANAPARA_FAIZ = A against GLBL_BAKIYE.ACCOUNT_BALANCE of the commission account. This reconciliation sums original installment amounts without deducting ODENEN_TUTAR or filtering DURUM or due date. An unequal comparison invokes R with branch, customer and main account.

##### 2. Stage commission amounts

INSERT into KRD_KOM_EOD from KRD_TESIS joined to the main CS_ACCOUNT and GL_SEGMENT_DEFINE_VWN. Require the commission-plan flag Y. Calculate KOM_ODENILMELI as the sum of NVL(TAKSIT_TUTAR,0) minus NVL(ODENEN_TUTAR,0) for the same document, VADE <= PDATE, ANAPARA_FAIZ = A and DURUM = A. Default an empty sum to zero. Stage only when both the resulting due amount and commission-account balance are nonzero. Determine KOM_GEL_HES and KOM_OHD_HES via KRD_EOD.GET_GL_URUN_HESAP using the main account's BANK_ACCOUNT.

The INSERT has neither the P_DOC_NO filter nor the active-contract KDATE filter used by the initial reconciliation. It does not explicitly clear or deduplicate existing staging records. Thus the optional document is not an end-to-end restriction on this method.

##### 3. Accounting recognition

For every KRD_KOM_EOD row for PDATE with NULL STATUS, allocate a transaction FID and call KRD_EOD.M_FIS_KES:

| Field | Value |
|---|---|
| Debit | Loan branch, customer, commission subaccount |
| Credit | Same branch, KOM_GEL_HES, currency ID + 9000 |
| Amount | KOM_ODENILMELI |
| Segment parameters | Product, period and customer type explicitly NULL |
| Description | KREDIT KOMISSIYASININ TANINMASI |
| Operation branch | 801 |
| Transaction date | PDATE |

The output error number W is not explicitly tested. Update the staging TX_FID by ROWID after the call. For example, due unpaid installments of 30 and 20 result in a requested recognition amount of 50, assuming the selection criteria are satisfied.

##### 4. Schedule adjustment and completion

In a second loop over the same date's NULL-status records, reject a negative due amount through R. This check occurs after the journal loop. Call DO_COM_SCHEDULE_ALLIGNMENT with document, option T, due amount and plan type A. Mark all still-NULL staging rows for the same date and document as OK, not only the currently fetched ROWID. Multiple pending records for the same document can therefore affect repeated processing; no uniqueness rule is established by this body.

##### 5. Transaction scope and limitations

The routine directly inserts/updates staging data, and delegates posting and schedule updates. It has no explicit COMMIT, ROLLBACK or local exception handler. There is no direct CREATE_LOAN_HISTORY call. Whether posting commits or raises on errors is determined by KRD_EOD.M_FIS_KES, which is outside this source. A repeat run is not established to be idempotent.

**Source reference:** Body lines 8062–8204; Specification lines 442–443.

**Signature**

```sql
Procedure do_commission_recognition(p_doc_no varchar2 default null,
                                      Pdate    In Date Default Glbl.Getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Optional document filter for initial reconciliation only; later staging/posting scope is broader |
| `Pdate` | IN | Recognition date; must match GLBL_TARIH.AYSONU(Pdate) |

**Dependencies:** LOAN_OPERATION_DESC (via GET_TRN_CALLER_ID), GLBL_TARIH, GLBL_BAKIYE, KRD_EOD, KRD_KOM_EOD, KRD_KOM_PLAN_DETAY, KRD_TESIS, KRD_TEKLIF_DETAY, CS_ACCOUNT, GL_SEGMENT_DEFINE_VWN, TRN_BROKER; [do_com_schedule_allignment](#do-com-schedule-allignment). See [Dependency register](dependencies.md).

**Errors:** Non-month-end date, reconciliation mismatch or negative due amount invokes R. Posting error output is not explicitly checked. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

### Functions

<a id="get-amount-for-pen-calc-1"></a>
#### get_amount_for_pen_calc

**Type:** Function

**Description**

Determines the nonnegative monetary base for penalty accrual. This seven-parameter overload does not calculate the penalty rate or daily penalty amount; it adjusts the supplied overdue balance for selected overdue interest, guarantee coverage and the minimum overdue-principal threshold.

##### 1. Optional overdue-interest component

When P_IS_PEN_CALC_ON_INT = 'Y', the function sums NVL(PAYMENT_AMOUNT, 0) minus NVL(PAID_AMOUNT, 0) from interest schedule rows in LOAN_PAYMENT_PLAN. The interest row must be open, non-grace and belong to account group OVD_INT. It must join a principal grace-payment row of the same loan and plan date whose account type belongs to group MAIN. Account groups are resolved from LOAN_ACC_TYPES_PR. The code does not require the principal row to be open and does not apply a date cutoff in this query.

When the flag is not Y, the additional interest component remains zero. A negative calculated overdue-interest total or a negative supplied overdue balance invokes R before the guarantee calculation.

##### 2. Optional guarantee deduction

When P_IS_EXCLUDE_COLL_AMOUNT = 'Y', the function sums COMMITTED_AMOUNT across KRD_GUARANTEE_MAIN, KRD_GUARANTEE_RELATIONS and KRD_GUARANTEE_C1, joined by GUARANTEE_ID. It restricts the selection to FUND_TYPE = 1, GUARANTEE_SUB_TYPE = 'C3', nonzero committed amounts and the requested loan document. The aggregate defaults to zero. Otherwise the guarantee component remains zero.

##### 3. Threshold and maturity decision

Let B be NVL(P_OVD_BALANCE, 0), I the selected overdue interest, C the guarantee total and M NVL(P_OVERDUE_MIN_AMOUNT_MAIN, 0).

The combined overdue amount is B + I. If either interest-on-penalty is enabled or P_DATE is on or after P_LOAN_END_DATE, and the combined amount is at or below C + M, the base is zero. Otherwise the base is B + I - C. The final return is GREATEST(NVL(base, 0), 0).

The minimum threshold is a conditional gate, not a deduction from every positive result. Before maturity, with the interest flag disabled, the threshold gate does not apply. The final nonnegative clamp still applies.

##### 4. Illustrative scenarios

| Overdue B | Interest I | Guarantee C | Threshold M | Threshold gate active? | Returned base |
|---:|---:|---:|---:|---|---:|
| 500 | 50 | 100 | 20 | Yes | 450 |
| 100 | 10 | 100 | 20 | Yes | 0 |
| 110 | 0 | 100 | 20 | No | 10 |
| 50 | 0 | 100 | 20 | No | 0 |

These examples illustrate the formula, not database test results.

##### 5. Data and transaction behavior

The function reads payment-plan, account-type and guarantee records. It contains no direct DML, COMMIT or ROLLBACK. Negative input or aggregate values trigger the application error helper R; no local exception handler is present. The exact Oracle error number depends on R.

**Source reference:** supplied LOAN_API Body, lines 332–394; Specification, lines 87–94.

**Signature**

```sql
function get_amount_for_pen_calc(p_date                    in date,
                                   p_doc_no                  in varchar2,
                                   p_ovd_balance             in number,
                                   p_is_pen_calc_on_int      in varchar2,
                                   p_is_exclude_coll_amount  in varchar2,
                                   p_overdue_min_amount_main in number,
                                   p_loan_end_date           in date)
    return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Effective/processing date |
| `p_doc_no` | IN | Loan document identifier |
| `p_ovd_balance` | IN | Overdue balance included in the penalty base |
| `p_is_pen_calc_on_int` | IN | Y includes qualifying overdue interest and activates the threshold gate |
| `p_is_exclude_coll_amount` | IN | Y deducts qualifying committed guarantees |
| `p_overdue_min_amount_main` | IN | Minimum overdue-principal threshold used in the conditional zero-base test |
| `p_loan_end_date` | IN | Contractual loan end date |

**Returns:** `number` result; interpretation follows the documented purpose and source processing.

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-interest-calc-dates"></a>
#### get_interest_calc_dates

**Type:** Function

**Description**

Builds an ordered date collection for interest calculation using the logical banking date GLBL.GETSYSDATE, the previous calculation-access date, current processing phase and configured calculation timing. It can include previously missed calendar dates.

##### 1. Processing mode validation

P_EOD_SOD and P_INT_CALC_AT are uppercased into VARCHAR2(1) and VARCHAR2(3) variables. Accepted phase codes are E/S and accepted calculation timings EOD/SOD. Unsupported values invoke R. The code uses NOT IN, so NULL is not rejected by those checks; a NULL timing reaches the final invalid-timing branch. Inputs exceeding local variable widths can fail during assignment.

##### 2. Determine calculation window

Let B be GLBL.GETSYSDATE, W the next working day returned by GLBL_TARIH.SONRAKI_ISGUNU(B), and M the last calendar day of B's month. The special month-opening condition is GLBL_TARIH.AYBASI(B) = B and the day number of B is not 01.

| Timing and condition | First date F | Last boundary L |
|---|---|---|
| EOD timing, S phase and special month opening | First calendar day of month | B |
| Other EOD timing | B | LEAST(W, M + 1) |
| SOD timing, special month opening | First calendar day of month | LEAST(W, M) |
| Other SOD timing | B | LEAST(W, M) |

The SOD-timing branch does not otherwise distinguish E and S after initial validation. The exact business calendar is controlled by GLBL_TARIH.

##### 3. Backfill and current-window generation

First advance P_LAST_CALC_ACCESS_DATE by one day repeatedly, collecting dates strictly before F. Then append F and successive calendar dates, stopping when the next date is greater than or equal to L. Thus L is normally exclusive. Because the second loop appends before testing, F is included even when F equals L or is later than L. The collection is not restricted to business days.

A NULL last-access date makes the first loop unable to reach its exit condition; callers must supply a valid date. The function also does not suppress the current window when the last-access date is already at or after F.

##### 4. Illustrative date sequence

Assume B is Friday 12 June, W is Monday 15 June, EOD timing, E phase, and previous access is 10 June. The backfill contributes 11 June, and the current window contributes 12, 13 and 14 June. The returned sequence is 11–14 June, not 15 June. This example assumes the stated working-day calendar.

##### 5. Difference from GET_INTEREST_CALC_DATES_EX

The EX variant uses an explicit reference date, omits backfill and caps the ordinary EOD window at month-end rather than month-end + 1. These differences matter when selecting a routine for historical or month-end processing.

No direct DML or transaction control occurs. Dependencies include GLBL.GETSYSDATE and GLBL_TARIH calendar routines.

**Source reference:** supplied LOAN_API Body, lines 1452–1514; Specification, lines 124–127.

**Signature**

```sql
function get_interest_calc_dates(p_last_calc_access_date in date,
                                   p_eod_sod               in varchar2,
                                   p_int_calc_at           in varchar2)
    return loan_api.g_date_tab_type;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_last_calc_access_date` | IN | Previous calculation-access date; used to backfill omitted dates |
| `p_eod_sod` | IN | EOD/SOD processing selector |
| `p_int_calc_at` | IN | Configured calculation timing EOD or SOD |

**Returns:** Ordered G_DATE_TAB_TYPE collection containing backfill and current-window dates.

**Dependencies:** `GLBL_TARIH` · [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-interest-calc-dates-ex"></a>
#### get_interest_calc_dates_ex

**Type:** Function

**Description**

Constructs a calendar-date collection for a caller-supplied reference date. Unlike GET_INTEREST_CALC_DATES, it does not use the logical banking date or backfill dates since a prior calculation.

##### 1. Phase and timing inputs

P_DATE is assigned as the local reference date. The processing phase and timing are uppercased into VARCHAR2(1) and VARCHAR2(3) variables. Accepted values are E/S and EOD/SOD respectively. Unsupported values invoke R; NOT IN comparisons do not themselves reject NULL, and NULL timing reaches the final invalid-timing branch.

##### 2. Window selection

Let B = P_DATE, W = GLBL_TARIH.SONRAKI_ISGUNU(B), M = LAST_DAY(B). The special month-opening condition is GLBL_TARIH.AYBASI(B) = B and B is not the first calendar day of its month.

| Timing and condition | First date F | Last boundary L |
|---|---|---|
| EOD timing, S phase and special month opening | First calendar day of month | B |
| Other EOD timing | B | LEAST(W, M) |
| SOD timing, special month opening | First calendar day of month | LEAST(W, M) |
| Other SOD timing | B | LEAST(W, M) |

The important distinction from the non-EX function is the ordinary EOD boundary M rather than M + 1.

##### 3. Collection behavior and boundary cases

The loop appends F, advances by one calendar day and exits when the incremented date reaches or exceeds L. The boundary is normally exclusive; F is nevertheless appended even when F equals or exceeds L. Non-working days within the interval are included. A NULL reference date may lead to NULL boundaries and a loop that cannot satisfy its exit condition; this input is not explicitly guarded.

For example, with reference date 29 January, next working day 1 February and EOD timing/E phase, the EX variant returns 29 and 30 January. Under equivalent logical-date conditions the non-EX current window includes 31 January as well. These are illustrative calendar assumptions.

##### 4. Dependencies and side effects

Uses GLBL_TARIH.AYBASI and SONRAKI_ISGUNU to establish the date window. It returns G_DATE_TAB_TYPE and contains no direct DML, COMMIT or ROLLBACK. No actual accrual is performed by this function.

**Source reference:** supplied LOAN_API Body, lines 1516–1570 (date-generation function); Specification, lines 129–132.

**Signature**

```sql
function get_interest_calc_dates_ex(p_date        in date,
                                      p_eod_sod     in varchar2,
                                      p_int_calc_at in varchar2)
    return g_date_tab_type;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Explicit reference date used to derive the calendar window |
| `p_eod_sod` | IN | EOD/SOD processing selector |
| `p_int_calc_at` | IN | Configured calculation timing EOD or SOD |

**Returns:** Ordered G_DATE_TAB_TYPE collection for the reference-date window, without historical backfill.

**Dependencies:** `GLBL_TARIH` · [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-basis-year-days-cnt"></a>
#### get_basis_year_days_cnt

**Type:** Function

**Description**

Returns the annual denominator configured for a loan interest calculation convention, independently of the calculation interval.

##### 1. Configuration resolution

Select exactly one row from LOAN_INT_CALC_TYPES_PR where UPPER(INT_CALC_TYPE) equals UPPER(P_INT_CALC_TYPE). Unlike GET_INTEREST_CALC_INFO, this lookup does not additionally filter by RATE_TYPE or INT_RATE_PERIODICITY. Multiple rows with the same convention name therefore cause the lookup handler to invoke R.

##### 2. Annual basis calculation

When YEAR_DAY_COUNT equals ACT, calculate the last day of the input date's year as ADD_MONTHS(TRUNC(P_DATE,'YEAR'),12)-1, format its day-of-year (DDD), and convert to NUMBER. Under the usual Gregorian session calendar this gives 366 for a leap year and 365 otherwise.

For any other YEAR_DAY_COUNT value, convert the configured text directly to NUMBER. The function returns NVL(result,0). Thus NULL configuration, or a NULL date in the ACT branch, can yield zero. No independent positive-denominator check is present.

| Configuration | Reference year | Illustrative result |
|---|---:|---:|
| ACT | 2024 | 366 |
| ACT | 2026 | 365 |
| 360 | 2026 | 360 |

##### 3. Errors and usage

Any failure during the SELECT INTO invokes R with the convention name and table. A nonnumeric fixed denominator can raise a conversion exception outside that handler. The function returns the denominator only; callers calculate accrual amounts and must ensure the denominator is suitable for division. No direct DML or transaction control.

**Source reference:** supplied Body lines 2523–2549; Specification lines 196–197.

**Signature**

```sql
function get_basis_year_days_cnt(p_int_calc_type in varchar2,
                                   p_date          in date) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_int_calc_type` | IN | Convention name matched case-insensitively |
| `p_date` | IN | Reference date for actual-year denominator; unused for fixed numeric bases |

**Returns:** NUMBER annual day-count denominator; NULL result becomes zero.

**Dependencies:** LOAN_INT_CALC_TYPES_PR; [get_interest_calc_info](#get-interest-calc-info). See [Dependency register](dependencies.md).

**Errors:** Configuration lookup failures invoke R; numeric conversion errors can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="do-loan-delay-int-rate-upd"></a>
#### do_Loan_Delay_Int_Rate_Upd

**Type:** Procedure

**Description**

Attempts to update the debit interest rate of open tracking accounts for matured loan facilities when a nonzero account balance remains. The source comment describes updating the tracking-balance interest rate after maturity.

##### 1. Selection of facilities and accounts

Use GLBL.GETSYSDATE as the processing date. Join KRD_TESIS to CS_ACCOUNT by MUSTERI_NO = ACCOUNT_NO and TAKIP_HESAP_NO = ACCOUNT_SUB. An account qualifies when its signed net balance (daily credit minus daily debit plus credit minus debit, with NULL values replaced by zero) is nonzero, ACC_CLOSED_DATE is NULL and VADE_TAR is strictly earlier than the logical date. A facility maturing on the logical date is not included.

The join does not explicitly match branch identifiers or filter account type. The selected account's branch, account number and subnumber are used later for the update.

##### 2. Determine the proposed rate and compare

Call LOAN_API.GET_DELAY_INT_RATE(SENED_NO, 'SON') for every selected facility/account combination. Compare NVL(DEBIT_INTEREST_RATIO,0) to NVL(proposed rate,0). Only unequal values enter the loop. No account update is performed when the two comparison values are equal.

##### 3. Zero-rate protection and update

If the proposed rate is NULL or zero and the existing debit interest rate is nonzero, invoke R with a message stating that the final delay interest rate is zero while the current delay interest rate is not zero.

Otherwise the UPDATE assigns the proposed rate directly to CS_ACCOUNT.DEBIT_INTEREST_RATIO using the selected BRANCH_ID, ACCOUNT_NO and ACCOUNT_SUB. It does not update KRD_TESIS, create a journal or register loan history in this routine. No affected-row validation follows the UPDATE.

##### 4. Documented SON behavior

The supplied GET_DELAY_INT_RATE implementation only maps ADI to GEC_F_ORAN; SON has no matching DECODE branch. On successful lookup SON returns NULL, while an exception returns zero. With that implementation, an existing nonzero rate triggers the zero-rate validation and an existing zero or NULL rate is excluded by the comparison. A successful nonzero final-rate update cannot be demonstrated from these two supplied implementations alone, assuming R raises on the validation failure. This existing behavior was reviewed and confirmed as known by the project reviewer; it is not tracked here as an unresolved defect. No alternative SON calculation is inferred.

##### 5. Error handling and transaction control

The inner per-account WHEN OTHERS handler invokes R with branch, customer, original loan account number and SQLERRM. The routine does not explicitly roll back or commit. The behavior of R determines whether the failure propagates or later candidates can be processed. No scheduler frequency or execution order is established by the supplied body.

**Source reference:** supplied LOAN_API Body, lines 8914–8953; Specification, line 477.

**Signature**

```sql
Procedure do_Loan_Delay_Int_Rate_Upd;
```

**Parameters:** None.

**Dependencies:** GLBL.GETSYSDATE, KRD_TESIS, CS_ACCOUNT; [Get_Delay_Int_Rate](#get-delay-int-rate).

**Errors:** A zero or NULL proposed rate with a nonzero current rate invokes R; per-account failures are reported with loan/account context. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-delay-int-rate"></a>
#### Get_Delay_Int_Rate

**Type:** Function

**Description**

Returns the delayed-interest rate expression implemented by the supplied body for a loan document and delay-type selector. The function must be read together with [do_Loan_Delay_Int_Rate_Upd](#do-loan-delay-int-rate-upd), which requests the SON type.

##### 1. Source lookup and rate selection

Select URUN_KOD, FAIZ_ORAN and a computed value from KRD_TEKLIF_DETAY where SENED_NO = P_LOAN_ID. URUN_KOD and FAIZ_ORAN are fetched into local variables but do not affect the returned expression in the supplied implementation.

The rate expression is DECODE(P_DELAY_TYPE, 'ADI', GEC_F_ORAN) multiplied by a day-count factor. The factor is 360 only when the substring following the first slash in INT_CALC_TYPE is exactly '360'; otherwise it is 365. A NULL convention also takes the 365 default branch.

##### 2. Return cases and illustration

| Selector / lookup outcome | Returned value |
|---|---|
| ADI, suffix exactly 360 | GEC_F_ORAN × 360 |
| ADI, other suffix | GEC_F_ORAN × 365 |
| SON or any other nonmatching selector, successful lookup | NULL |
| Any raised exception | 0 |

For example, if GEC_F_ORAN = 0.05 and the suffix is 360, the function returns 18. The numerical units of GEC_F_ORAN are not independently established here. A convention string such as 30/360 AZ does not have an exact 360 suffix and therefore takes the 365 branch.

##### 3. SON selector behavior in the updater

DO_LOAN_DELAY_INT_RATE_UPD calls this function with SON, but the supplied DECODE has no SON branch. This existing behavior was reviewed and confirmed as known by the project reviewer; the supplied implementation is documented as written. A successful SON lookup therefore produces NULL; a lookup exception produces zero. The updater treats NULL as zero for comparison and validation.

##### 4. Error handling and effects

WHEN OTHERS returns zero, including missing or duplicate loan rows and conversion/lookup exceptions. This masks the distinction between an actual zero rate and an unsuccessful lookup. The function reads KRD_TEKLIF_DETAY and contains no DML or transaction control.

**Source reference:** supplied LOAN_API Body, lines 2937–2961; Specification, lines 225–226.

**Signature**

```sql
Function Get_Delay_Int_Rate(p_Loan_Id    In Varchar2,
                              p_Delay_Type In Varchar2) Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Loan_Id` | IN | Loan document number matched against KRD_TEKLIF_DETAY.SENED_NO |
| `p_Delay_Type` | IN | ADI selects GEC_F_ORAN; SON and other values have no matching branch in supplied body |

**Returns:** NUMBER computed rate for ADI, NULL for an unmatched selector on successful lookup, or zero on exception.

**Dependencies:** KRD_TEKLIF_DETAY; [do_Loan_Delay_Int_Rate_Upd](#do-loan-delay-int-rate-upd).

**Errors:** All caught exceptions return zero; unsupported selectors can return NULL without an exception. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-amount-for-pen-calc-2"></a>
#### get_amount_for_pen_calc

**Type:** Function

**Description**

Returns an overdue-plan amount for ordinary penalty processing or a day-count-weighted amount for special-day catch-up processing. This four-parameter overload is distinct from the seven-parameter overload that adjusts a supplied overdue balance for guarantees and minimum thresholds.

##### 1. Special-period configuration check

First SELECT FID from LOAN_SPECIAL_DAYS_PR where P_DATE lies inclusively between START_DATE and END_DATE. Multiple matches invoke R with a date-specific error. All other lookup exceptions are suppressed in this block, including NO_DATA_FOUND. The selected FID is not used afterward. Thus this check does not itself determine the calculation mode.

##### 2. Ordinary mode: P_FOR_SPEC_DAYS = N

Select open rows in LOAN_PAYMENT_PLAN for the document, joined by ACC_TYPE to LOAN_ACC_TYPES_PR, with HAS_PAYMENT_PLAN_YN = 'Y' and group OVD_MAIN or OVD_INT. Require PLAN_DATE <= P_DATE.

Exclude a row if there exists a special-days record for which both PLAN_DATE and P_DATE lie between START_DATE and END_DATE + 1, inclusive. This excludes overdue obligations originating within that interval while the processing date is also within the extended interval.

Sum outstanding amounts (NVL(PAYMENT_AMOUNT,0) - NVL(PAID_AMOUNT,0)), defaulting to zero. The interest convention parameter is not used in this branch.

##### 3. Special-day mode: P_FOR_SPEC_DAYS = Y

Use the same document, open-plan and account-group conditions. Join each eligible installment to special-days records where its PLAN_DATE lies between START_DATE and END_DATE, inclusive, and P_DATE = END_DATE + 2.

For each matching row, multiply its outstanding amount by GLBL_FAIZ.DAY_COUNT_BASIS_NEW with STARTDATE = installment PLAN_DATE, ENDDATE = special-period END_DATE + 1 and BASIS = P_INT_CALC_TYPE. Sum these weighted values and default to zero. This query does not select all earlier overdue installments; it targets obligations dated within the matching special period. Multiple matching period rows may contribute multiple terms; the initial overlap check tests the processing date rather than these installment-to-period joins.

##### 4. Illustrative timeline

Suppose a special period runs from 10 June to 12 June and an eligible overdue installment dated 11 June has 1,000 outstanding. In ordinary mode it is excluded on 12 and 13 June under the extended-period predicate. In special mode on 14 June, the contribution is 1,000 × the day-count fraction returned for 11–13 June. If the helper returns 2/365, the illustrative contribution is approximately 5.47945. The function does not multiply this value by a contractual penalty rate or round it to cents.

##### 5. Return, errors and effects

For both modes, return GREATEST(0,aggregate). Any selector other than exact Y or N (including NULL) reaches the ELSE branch and invokes R. No direct DML, COMMIT or ROLLBACK. Main-query and day-count-service errors are not caught locally.

**Source reference:** supplied LOAN_API Body, lines 3175–3234; Specification, lines 266–270.

**Signature**

```sql
Function get_amount_for_pen_calc(p_doc_no        In Varchar2,
                                   P_date          In Date,
                                   p_for_spec_days in varchar2 default 'N',
                                   p_int_calc_type in varchar2 default null)
    Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `P_date` | IN | Processing date used for plan eligibility and special-period timing |
| `p_for_spec_days` | IN | N for ordinary amount; Y for weighted special-period catch-up |
| `p_int_calc_type` | IN | Convention passed to DAY_COUNT_BASIS_NEW in Y mode |

**Returns:** NUMBER nonnegative ordinary outstanding amount or special-day-weighted aggregate, according to mode.

**Dependencies:** LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, LOAN_SPECIAL_DAYS_PR, GLBL_FAIZ.DAY_COUNT_BASIS_NEW; [seven-parameter overload](#get-amount-for-pen-calc-1). See [Dependency register](dependencies.md).

**Errors:** Multiple special-period matches in initial check or invalid mode invoke R; other initial lookup errors are ignored. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-flow-ratio-info"></a>
#### get_flow_ratio_info

**Type:** Function

**Description**

Returns an initialized LOAN_FLOW_RATE_TAB collection containing the configured interest-rate intervals for a loan. It optionally clips interval start dates to a reference date. The method is a data accessor, not an interest calculator.

##### 1. Filter and date projection

Read LOAN_FLOW_RATIO_INFO by exact DOC_NO.

| P_FULL_INFO | Selected records | Returned BEGIN_DATE |
|---|---|---|
| Y | All matching document rows | Original BEGIN_DATE |
| N (default) | END_DATE >= P_DATE | GREATEST(original BEGIN_DATE, P_DATE) |
| Other or NULL | No matching rows | Not applicable |

END_DATE is returned unchanged. The default mode includes intervals ending exactly on P_DATE. It does not require the interval to start before the reference date, so future intervals are included. No maturity-date join or interval-overlap validation is present.

For example, assume rate intervals 1–31 January (12%) and 1–28 February (14%). With P_DATE = 15 January and P_FULL_INFO = N, the first returned interval starts on 15 January and the second remains unchanged. With Y, both original intervals are retained.

##### 2. Construct result records

For each selected row, append LOAN_FLOW_RATE_TYPE with BEGIN_DATE, END_DATE and INT_RATIO from the query. Set OFFER_AMOUNT, MAIN_PYMT_PERIOD and INT_PYMT_PERIOD to NULL explicitly. The function does not return PEN_INT_RATIO, although the source table contains interest-rate information used elsewhere for penalty calculations.

The cursor has no ORDER BY; collection order is not a documented chronological guarantee. Duplicate or overlapping intervals are returned without merging or rejection.

##### 3. Empty results and side effects

Return the initialized collection even if it contains no elements. A NULL reference date with N mode normally yields no selected rows. No explicit DML, COMMIT, ROLLBACK or local exception handler. The consumer must interpret the intervals and ensure rate coverage when required.

**Source reference:** Body lines 9583–9611.

**Signature**

```sql
FUNCTION get_flow_ratio_info(p_doc_no    VARCHAR2,
                               p_date      DATE DEFAULT glbl.getsysdate,
                               p_full_info varchar2 default 'N')
    RETURN LOAN_FLOW_RATE_TAB;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_date` | IN | Reference date for N-mode selection and lower-bound clipping |
| `p_full_info` | IN | Y returns original intervals; N returns intervals ending on/after reference date |

**Returns:** Initialized LOAN_FLOW_RATE_TAB; each element contains interval start/end and interest ratio, with the other three constructor fields NULL.

**Dependencies:** LOAN_FLOW_RATIO_INFO, LOAN_FLOW_RATE_TAB, LOAN_FLOW_RATE_TYPE. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; query or collection errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-stop-ratio-info"></a>
#### get_stop_ratio_info

**Type:** Function

**Description**

Returns configured interest-calculation stop intervals associated with a loan. It filters by requested account-group type and optionally clips interval starts to a reference date. It does not determine whether interest is actually calculated during an interval.

##### 1. Loan and account-group selection

Join LOAN_STOP_RATIO_INFO to KRD_TEKLIF_DETAY by document. Require the requested DOC_NO and at least one of the following predicates:

- ACC_GROUP_TYPE = NVL(P_INFO_TYPE, ACC_GROUP_TYPE)
- P_INFO_TYPE = ALL
- ACC_GROUP_TYPE = ALL

The default P_INFO_TYPE is INT; therefore INT and ALL intervals are normally returned. P_INFO_TYPE = ALL also admits rows with NULL ACC_GROUP_TYPE through its independent OR predicate. A NULL P_INFO_TYPE matches any non-NULL ACC_GROUP_TYPE through the first predicate. No contract-closure condition is applied.

##### 2. Full versus reference-date mode

| P_FULL_INFO | Date selection | Returned start |
|---|---|---|
| Y | All group-matching intervals | Original BEGIN_DATE |
| N | END_DATE >= LEAST(P_DATE, BITME_TAR) | GREATEST(BEGIN_DATE, P_DATE) |
| Other or NULL | No rows | Not applicable |

END_DATE remains unchanged. The maturity cap applies only to the selection cutoff, not to the returned start. For example, if maturity is 31 January, reference date is 10 February and a stop interval ends 5 February, it can pass the filter but return a start of 10 February, later than its end. No clipping to the returned end or validity check is performed. NULL P_DATE or BITME_TAR makes the N-mode cutoff NULL.

##### 3. Output fields and ordering

Append a LOAN_STOP_RATE_TYPE with BEGIN_DATE and END_DATE for each selected record. The collection does not preserve ACC_GROUP_TYPE or CALC_INT_IN_STOP as fields. There is no ORDER BY, deduplication or merge of overlapping intervals. A missing matching contract yields an empty initialized collection rather than a scalar lookup error.

##### 4. Side effects and relationship

No explicit DML, COMMIT, ROLLBACK or local exception handler. The returned intervals are used by other calculations, including [get_plan_error](#get-plan-error); their interpretation belongs to those consumers. Compare [get_flow_ratio_info](#get-flow-ratio-info), which has no maturity join and returns INT_RATIO with each interval.

**Source reference:** Body lines 9612–9641.

**Signature**

```sql
FUNCTION get_stop_ratio_info(p_doc_no    VARCHAR2,
                               p_date      DATE DEFAULT glbl.getsysdate,
                               p_full_info varchar2 default 'N',
                               p_info_type varchar2 default 'INT')
    RETURN LOAN_STOP_RATE_TAB;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_date` | IN | Reference date for N-mode clipping; selection uses the earlier of this date and maturity |
| `p_full_info` | IN | Y preserves original intervals; N filters by date and clips starts |
| `p_info_type` | IN | Account-group selector; ALL records are included for specific selectors |

**Returns:** Initialized LOAN_STOP_RATE_TAB with begin/end date records; empty when no rows qualify.

**Dependencies:** LOAN_STOP_RATIO_INFO, KRD_TEKLIF_DETAY, LOAN_STOP_RATE_TAB, LOAN_STOP_RATE_TYPE. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; query or collection errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-incorrect-days"></a>
#### get_incorrect_days

**Type:** Function

**Description**

Returns a pipelined sequence of integer day identifiers. Despite the name and the later calendar-specific logic, the supplied active path emits every integer from 1 through 31 independently of P_DATE.

##### 1. Actual execution path

The first executable loop runs T from 1 to 31 and calls PIPE ROW(NUMBER_RT(N => T)) for each value. An unconditional RETURN follows immediately. No date calculation or date validation is performed before that return.

The function therefore emits 31 rows even for February, months of 30 days, or a NULL input. A SQL consumer can read the values through TABLE(GET_INCORRECT_DAYS(...)); a consumer requiring ordered SQL output should specify ORDER BY N.

##### 2. Unreachable calendar logic

After the unconditional return, the body contains day/month extraction and LAST_DAY calculations. That unreachable code would emit 28–31 for a non-leap-year February 28, 29–31 for the relevant leap-year February dates (and the other February end-date condition), or 30–31 for day 30 of a 30-day month. It is not part of the current effective function behavior.

The source does not establish why the early return was introduced or whether callers are intended to rely on it. No alternative calendar policy is inferred.

##### 3. Practical results

| P_DATE | Current emitted identifiers | Number of rows |
|---|---|---:|
| 2026-02-28 | 1 through 31 | 31 |
| 2024-02-29 | 1 through 31 | 31 |
| 2026-04-30 | 1 through 31 | 31 |
| NULL | 1 through 31 | 31 |

No table access, DML, COMMIT or ROLLBACK occurs in the active path. See [get_incorrect_days_count](#get-incorrect-days-count) for its distinct NULL-input handling.

**Source reference:** Body lines 9642–9681.

**Signature**

```sql
function get_incorrect_days(p_date date) return NUMBER_TT
    pipelined;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Declared date input; not used by the currently reachable pipelined path |

**Returns:** Pipelined NUMBER_TT containing 31 NUMBER_RT rows with N = 1 through 31.

**Dependencies:** NUMBER_TT, NUMBER_RT. See [Dependency register](dependencies.md).

**Errors:** No explicit business error in the reachable path. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="get-incorrect-days-count"></a>
#### get_incorrect_days_count

**Type:** Function

**Description**

Returns the number of rows produced by GET_INCORRECT_DAYS for a non-NULL date, or a dedicated sentinel for NULL.

##### 1. NULL-input guard

If P_DATE IS NULL, return -1 immediately. The pipelined helper is not invoked in this case. This differs from directly invoking GET_INCORRECT_DAYS(NULL), which emits 31 rows.

##### 2. Count the helper's output

For non-NULL input, SELECT COUNT(*) FROM TABLE(GET_INCORRECT_DAYS(P_DATE)) into L_COUNT and return it. Because the supplied helper's active path always emits 1 through 31, the current normal return value for every non-NULL date is 31. The wrapper itself does not hardcode 31; its result depends on the helper.

| Input | Current result |
|---|---:|
| 28 February in a non-leap year | 31 |
| 29 February in a leap year | 31 |
| Any other non-NULL date | 31 |
| NULL | -1 |

The method is therefore not currently a count of calendar-invalid day numbers for a given month. If the helper's implementation changes, non-NULL results can change without altering this wrapper.

##### 3. Side effects

No direct database table access beyond querying the pipelined collection, no DML, COMMIT or ROLLBACK, and no explicit exception handler. The helper's execution errors propagate.

**Source reference:** Body lines 9682–9693.

**Signature**

```sql
function get_incorrect_days_count(p_date date) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Date passed to the helper; NULL returns -1 without invoking it |

**Returns:** NUMBER: -1 for NULL input; otherwise row count from GET_INCORRECT_DAYS (currently 31).

**Dependencies:** [get_incorrect_days](#get-incorrect-days), NUMBER_TT. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; helper or SQL exceptions propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-interest-penalties-and-rates)

---

<a id="domain-delinquency-and-status"></a>
## Delinquency and status

**Responsibility:** Determines overdue transitions, overdue dates, and related overdue processing.

[↑ API Index](#api-index)

### Procedures

<a id="do-overdue-transit-operation"></a>
#### do_overdue_transit_operation

**Type:** Procedure

**Description**

Transfers eligible standard-loan installments into overdue or transit accounts, updates payment-plan classifications and records the corresponding accounting operation. Candidate determination and actual movement are separate phases.

##### 1. Prepare the operation queue

Call the private PREPARE_LOANS_FOR_OVD_TRS twice, for MAIN and INT, with the requested date, branch range and optional document. Each invocation deletes the matching scope from LOAN_OVERDUE_TRANSIT_QUEUE and inserts newly classified candidates. COMMIT immediately after both preparations; this boundary precedes contract-level processing.

The private helper reads scheduled outstanding amounts and account groups, derives product and contract grace settings, and calls [get_ovd_trs_oper_type](#get-ovd-trs-oper-type). Its ordinary branch selects open nonzero plan rows for non-tranche loans without penalty-on-interest; the penalty-on-interest branch includes eligible grace rows and groups interest with principal grace obligations where configured. The ordinary branch checks EOD_PROGRAMS_EXCEPTION with operation LO; the second branch does not contain that exclusion. Product 50001 is excluded unless a specific document is requested. Only non-NULL classified operations enter the queue.

##### 2. Select transaction groups

Iterate DISTINCT document, offer, operation, loan status, product and branch combinations from the queue, restricting the requested document and inclusive branch range (NULL bounds become 0 and 999999). The cursor explicitly excludes two hardcoded document identifiers; their business justification is not established by the source and the identifiers are omitted here. IS_GRACE_APPLIED_IN_TRS_ACC is set to the literal Y in this cursor.

For each group, initialize the metadata workspace, delete prior batch errors for the date/operation/document, clear the journal collection, reject a missing product code and allocate a transaction FID.

##### 3. Snapshot and account creation

Log LOAN_PAYMENT_PLAN against the transaction FID before modifying plan rows. Count linked CS_ACCOUNT rows of type OVD_MAIN for OVERDUE or MAIN_TRS for TRANSIT. If the count is zero, call CREATE_ACCOUNT with the document, operation and FID. Account creation is configuration-driven; this check is not an exhaustive verification of every target account.

##### 4. Resolve movements and accounting entries

Aggregate queued amounts by operation, original account type, group, document and overdue grace days. Match LOAN_OVERDUE_MAPPING for the operation and grace-in-transit flag. Translate both configured source and target types from NORM into the current loan status via GET_ACC_TYPE_BY_STATUS. Join the resolved account types to CS_ACCOUNT and retrieve the contract number for the journal description.

For each positive aggregate, debit the destination account and credit the source account for the same amount. Generate both descriptions via LOAN_REPORT_API.GET_LOAN_MESSAGE with the source/target-specific message and contract details. No journal pair is appended for a nonpositive aggregate, although the plan-update loop is still reached.

##### 5. Move scheduled obligations

Select matching open source installments by document, original account type, plan date on or before P_DATE and queue operation. For each source row:

1. Set its PAYMENT_AMOUNT to NVL(PAID_AMOUNT,0), and IS_CLOSED to Y.
2. Add its original outstanding amount (PAYMENT_AMOUNT minus PAID_AMOUNT) to any matching destination row of the same document/date/type.
3. Set destination IS_CLOSED to N; assign OVERDUE_DATE for OVERDUE or TRANSIT_DATE for TRANSIT, with the other date set to NULL.
4. If no destination row exists, insert one with that outstanding amount, PAID_AMOUNT zero, original REMAIN_AMOUNT and SCHE_UPD_TYPE, and the applicable transition date.

Illustration: a source installment of 200 with 50 already paid contributes 150 to the destination plan. The old row remains as a closed installment of 50. If a destination row already has payment amount 40, its new scheduled amount is 190. These amounts illustrate the code, not a production execution.

The procedure updates existing rows without a uniqueness/affected-row validation beyond checking whether the destination UPDATE affected zero rows.

##### 6. Preserve grace settings and invalidate accrual access

For each movement group, populate KRD_TEKLIF_DETAY.OVERDUE_GRACE_DAYS_MAIN or OVERDUE_GRACE_DAYS_INT from the queue only when the corresponding contract field is NULL and the account group belongs to the relevant principal or interest family. Existing configured values are preserved. Set LAST_CALC_ACCESS_DATE to NULL, allowing subsequent interest processing to re-evaluate access dates.

##### 7. Additional transfer for calculated transit interest

For OVERDUE only, separately inspect nonzero balances on TRS_CALC_INT and matching OVD_CALC_INT accounts for the document. Resolve mapping account types by status and create a debit to OVD_CALC_INT and credit to TRS_CALC_INT for the absolute net source balance, including daily movements. This supplementary cursor does not explicitly filter the mapping's operation code or grace flag. No additional schedule-row move occurs in this branch.

##### 8. Posting, history and control

Resolve the caller by operation, call DO_JOURNAL_ENTRY with POST and EOD flag Y, then FINALIZE_ADDTIONAL_PROCESS with document and offer. Create I-mode loan history for P_DATE with additional EOD_SOD = E. Call DO_PLAN_CONTROL with the document only (its default logical date applies, not necessarily P_DATE).

##### 9. Transaction boundaries and error isolation

COMMIT after each successfully processed group. The inner exception handler rolls back the current transaction and logs the error using the FID, date, operation, P_MIN_ID and document. The preparation commit and previously successful groups survive that rollback. The local FID is not reset before all early validations, so errors before its assignment can carry NULL or an earlier FID. At completion call HAS_BATCH_ERROR separately for TRANSIT and OVERDUE with the requested scope. External utility behavior is not established.

**Source reference:** Body lines 6931–7273; private preparation lines 636–913; Specification lines 437–440.

**Signature**

```sql
Procedure do_overdue_transit_operation(p_min_id number default null,
                                         p_max_id number default null,
                                         p_doc_no in varchar2 default null,
                                         p_date   in date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch filter; NULL becomes 0; also passed to batch-error utilities |
| `p_max_id` | IN | Inclusive upper branch filter; NULL becomes 999999 |
| `p_doc_no` | IN | Optional document restricting preparation and transaction selection |
| `p_date` | IN | Reference date for queue, transition dates and history; plan control uses its own default |

**Dependencies:** LOAN_OVERDUE_TRANSIT_QUEUE, LOAN_OVERDUE_MAPPING, LOAN_PAYMENT_PLAN, KRD_TEKLIF_DETAY, CS_ACCOUNT, TRN_BROKER, GNI_UTILITY, LOAN_REPORT_API; [get_ovd_trs_oper_type](#get-ovd-trs-oper-type), [table_log_operation](#table-log-operation), [create_account](#create-account), [do_journal_entry](#do-journal-entry). See [Dependency register](dependencies.md).

**Errors:** Missing product invokes R; per-group failures rollback and log batch errors. Preparation and final utility errors are outside the per-group handler. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-delinquency-and-status)

---

### Functions

<a id="get-ovd-trs-oper-type"></a>
#### get_ovd_trs_oper_type

**Type:** Function

**Description**

Classifies a loan installment as requiring an overdue transfer (OVERDUE), a transit transfer (TRANSIT), or no operation (NULL). It computes a decision only; it does not execute accounting transfers.

##### 1. Initial state and validation

The working plan date, account group, current balance, overdue balance, grace days and minimum threshold initially equal the supplied parameters. A negative original overdue balance invokes R before any special-mode processing. The original current balance is checked for negativity later, after the special-mode branches; the KOS early-return path bypasses that later check.

##### 2. INDIVIDUAL grace mode for interest

When P_OVERDUE_GRACE_DAYS_TYPE = 'INDIVIDUAL' and P_PLAN_TYPE = 'INT', the decision uses principal-plan information instead of the originally supplied interest balances. The function reads LOAN_PAYMENT_PLAN joined to LOAN_ACC_TYPES_PR for the specified document, with eligible payment-plan account groups MAIN, MAIN_TRS and OVD_MAIN, nonzero outstanding amounts and plan dates on or before P_DATE.

The outstanding amount is NVL(PAYMENT_AMOUNT,0) minus NVL(PAID_AMOUNT,0). The working current balance sums MAIN and MAIN_TRS amounts; the overdue balance sums OVD_MAIN amounts whose plan date plus the original grace days is on or before P_DATE. The working date is the maximum derived plan date (falling back to P_PLAN_DATE). The IS_CLOSED filter is commented out, so it does not restrict selection. If the working current balance is zero, the code replaces it with 0.1. This is an explicit decision input adjustment, not a posted financial amount.

##### 3. KOS grace mode for interest

When the mode is KOS and plan type INT, two queries evaluate qualifying principal and interest rows respectively. Both require the specified document, non-grace rows, nonzero outstanding amount, plan date on or before the processing date and loan maturity strictly after that date. The payment-plan eligibility and closed-row filters are commented out.

The principal query replaces the working date and balances and also sums the original scheduled payment amounts (not just remaining amounts). The interest query selects MAX(ACC_TYPE) across qualifying INT, INT_TRS and OVD_INT groups.

- If the summed principal payment amount is nonzero, return TRANSIT immediately, except when the selected interest account type is exactly INT_TRS, in which case return NULL.
- If the sum is zero, restore the original supplied current and overdue balances; the derived working plan date remains unchanged.

The account type obtained by MAX is not necessarily the most recent interest row. The business meaning of the KOS code itself is not established by the supplied package.

##### 4. Maturity, write-off and existing delinquency

Unless an earlier return occurred, adjust the grace settings using the original overdue balance (not the recalculated working balance):

| Condition (first match wins) | Minimum threshold | Grace days |
|---|---|---|
| Loan status WOFF | 0 | 0 |
| At/after maturity; original overdue balance zero or NULL | 0 | Unchanged |
| At/after maturity; original overdue balance positive | 0 | 0 |
| Before maturity; original overdue balance positive | Unchanged | 0 |
| Otherwise | Unchanged | Unchanged |

The original P_BALANCE is then checked for negative values. Both negative-balance checks call R; its exact error code and behavior are outside the verified scope.

##### 5. Decision rules

Evaluate the following conditions in order, using the working date and balances and adjusted settings. Let D = working plan date + grace days, A = working current balance + working overdue balance, M = minimum threshold.

| Priority | Condition | Return |
|---|---|---|
| 1 | Account group not OVD_MAIN/OVD_INT; D <= processing date; A > M | OVERDUE |
| 2 | Account group not MAIN_TRS/INT_TRS; and (D > processing date or A between 0.01 and M inclusive) | TRANSIT |
| 3 | Neither branch matched | NULL |

These are exact code conditions, not a guarantee that all possible input account groups are valid. NULL comparisons follow Oracle three-valued logic.

##### 6. Illustrative scenarios

For ordinary mode, MAIN group, plan date 10 June, grace days 3, threshold 20, current balance 100 and no prior overdue amount, before maturity: processing on 12 June yields TRANSIT; processing on 13 June yields OVERDUE. With a current balance of 20 on 13 June the result is TRANSIT, because the overdue condition requires strictly more than the threshold. For a pre-maturity contract with positive prior overdue balance the grace days become zero.

##### 7. Data access and side effects

Reads LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR and (for KOS) KRD_TEKLIF_DETAY. No direct DML, COMMIT or ROLLBACK is present. The private preparation routine uses this result to populate overdue/transit processing candidates.

**Source reference:** supplied LOAN_API Body, lines 990–1273; Specification, lines 96–108.

**Signature**

```sql
function get_ovd_trs_oper_type(p_date               in date,
                                 p_acc_type_group     in varchar2,
                                 p_plan_date          in date,
                                 p_overdue_grace_days in number,
                                 p_balance            in number,
                                 p_overdue_min_amount in number,
                                 p_ovd_balance        in number,
                                 p_loan_end_date      in date,
                                 p_loan_status        in varchar2,
                                 P_OVERDUE_GRACE_DAYS_TYPE IN VARCHAR2,
                                 P_PLAN_TYPE               IN VARCHAR2,
                                 p_doc_no                  IN VARCHAR2 DEFAULT NULL)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Effective/processing date |
| `p_acc_type_group` | IN | Account group used to classify the transition |
| `p_plan_date` | IN | Original installment date |
| `p_overdue_grace_days` | IN | Original grace period in days |
| `p_balance` | IN | Original non-overdue installment balance |
| `p_overdue_min_amount` | IN | Configured minimum overdue amount |
| `p_ovd_balance` | IN | Original existing overdue balance |
| `p_loan_end_date` | IN | Contractual maturity date |
| `p_loan_status` | IN | Loan status; WOFF disables both grace controls |
| `P_OVERDUE_GRACE_DAYS_TYPE` | IN | Grace mode; INDIVIDUAL and KOS have special interest branches |
| `P_PLAN_TYPE` | IN | Plan category; INT activates special grace-mode processing |
| `p_doc_no` | IN | Loan document identifier |

**Returns:** OVERDUE, TRANSIT or NULL (no selected operation).

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-delinquency-and-status)

---

<a id="get-ovd-date"></a>
#### get_ovd_date

**Type:** Function

**Description**

Determines the effective overdue date for reporting or penalty-period calculations, incorporating product thresholds, grace-mode configuration, tranche dispatch and maturity-related debt. The returned value is a date, not a number of overdue days.

##### 1. Configuration and standard threshold algorithm

The loan and product configuration are read by joining KRD_TEKLIF_DETAY to PKRD_TURKOD_PR on URUN_KOD and matching SENED_NO. Exactly one row is required. DEFAULT is the reporting mode and FOR_PEN_CALC is the penalty mode. An unsupported non-NULL mode invokes R; the NOT IN check does not explicitly reject NULL. The threshold is OVERDUE_MIN_AMOUNT_MAIN for OVD_MAIN, OVERDUE_MIN_AMOUNT_INT for OVD_INT and zero otherwise. Configured NULL thresholds are not replaced with zero.

The standard-plan threshold algorithm joins LOAN_PAYMENT_PLAN to LOAN_ACC_TYPES_PR by ACC_TYPE. It selects open, payment-plan-enabled rows with positive PAYMENT_AMOUNT minus NVL(PAID_AMOUNT,0), dated on or before P_DATE. It calculates the cumulative outstanding sum by document in ascending PLAN_DATE order using a ROWS window. The returned date is the earliest date where the cumulative sum is strictly greater than the relevant threshold. The first overdue row is therefore not necessarily the returned date. A threshold of 20 with installments of 10 on 1 June and 15 on 5 June yields 5 June once both are eligible. Equality with the threshold is insufficient. No qualifying threshold crossing yields NULL.

If WITH_TRANCHE_INFO_YN = 'Y', call LOAN_TRANCHE_API.GET_OVD_DATE with document, account type and date; the wrapper does not forward P_CALC_MODE. Otherwise, if product IS_PEN_CALC_ON_INT = 'Y', P_ACC_TYPE = 'OVD_MAIN' and P_CALC_MODE = 'FOR_PEN_CALC', combine eligible OVD_MAIN rows with eligible OVD_INT rows for which a same-date MAIN grace-payment row exists in the same document (payment-plan-enabled). The EXISTS check does not require that principal grace row to be open. Apply the cumulative principal threshold to the combined rows. This branch precedes the ordinary reporting logic.

##### 2. Product 50001 balance guard

Before tranche dispatch or standard schedule selection, for product 50001 and account selector OVD_MAIN or OVD_INT, query matching CS_ACCOUNT records and compute the maximum signed credit-minus-debit balance (including daily movements), defaulting to zero. When that maximum equals zero, immediately return NULL. This guard uses MAX, not SUM or ABS, and does not restrict closed accounts. The early return also bypasses the maturity fallback.

##### 3. Grace-mode selection in ordinary processing

When the tranche and combined penalty branches do not apply, NVL(OVERDUE_GRACE_DAYS_TYPE,'STANDART') determines the following paths:

| Mode | Result |
|---|---|
| STANDART or KOS | Earliest threshold crossing for the requested overdue account group |
| Other non-NULL value (including INDIVIDUAL) | GREATEST of the requested group's threshold-crossing date and the principal group's threshold-crossing date |

The second path separately applies the principal minimum threshold to OVD_MAIN and the requested group's threshold to that group. Oracle GREATEST returns NULL when either date is NULL; it is not a NULL-skipping maximum. For example, if interest crosses its threshold on 3 June and principal on 7 June, the second path yields 7 June. If principal has not crossed its threshold, the result is NULL before maturity fallback.

##### 4. Maturity fallback

If P_DATE is strictly later than BITME_TAR and the computed overdue date is NULL, calculate signed outstanding debt as SUM(NVL(DEBIT,0)+NVL(DAILY_DEBIT,0)-NVL(CREDIT,0)-NVL(DAILY_CREDIT,0)) from linked payable CS_ACCOUNT rows joined to account-type configuration. OVD_MAIN uses MAIN, MAIN_TRS and OVD_MAIN groups; OVD_INT uses COM, INT, INT_TRS and OVD_INT. If the signed total is positive, return maturity as the overdue date. Zero, negative or NULL debt does not activate the fallback. There is no fallback on maturity day itself.

##### 5. Comparison and operational effects

Unlike [get_ovd_date_old](#get-ovd-date-old), this version has the product 50001 guard and separate grace-mode logic. It does not calculate the number of grace days or modify payment rows. No direct DML, COMMIT, ROLLBACK or local exception handler is present. Loan/product lookup failures, dependent errors and SQL exceptions can propagate.

**Source reference:** supplied LOAN_API Body, lines 4060–4258; Specification, lines 254–258.

**Signature**

```sql
Function get_ovd_date(p_doc_no   varchar2,
                        p_acc_type varchar2,
                        p_date     date default glbl.getsysdate, 
                        p_calc_mode varchar2 default 'DEFAULT'
                        ) return date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_acc_type` | IN | Overdue account group, normally OVD_MAIN or OVD_INT |
| `p_date` | IN | Inclusive plan cutoff; also compared to maturity for fallback |
| `p_calc_mode` | IN | DEFAULT for reporting, FOR_PEN_CALC for combined principal/eligible interest logic |

**Returns:** DATE of threshold crossing, tranche-derived date, maturity fallback or NULL.

**Dependencies:** KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, CS_ACCOUNT, LOAN_TRANCHE_API. See [Dependency register](dependencies.md).

**Errors:** Unsupported non-NULL calculation mode invokes R; query and delegated errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-delinquency-and-status)

---

<a id="get-ovd-date-old"></a>
#### get_ovd_date_old

**Type:** Function

**Description**

Retains the earlier public overdue-date calculation. It shares the cumulative threshold and penalty-mode logic of GET_OVD_DATE, but has no product-50001 balance guard and does not apply the newer grace-mode-dependent date combination.

##### 1. Inputs, threshold calculation and tranche dispatch

The loan and product configuration are read by joining KRD_TEKLIF_DETAY to PKRD_TURKOD_PR on URUN_KOD and matching SENED_NO. Exactly one row is required. DEFAULT is the reporting mode and FOR_PEN_CALC is the penalty mode. An unsupported non-NULL mode invokes R; the NOT IN check does not explicitly reject NULL. The threshold is OVERDUE_MIN_AMOUNT_MAIN for OVD_MAIN, OVERDUE_MIN_AMOUNT_INT for OVD_INT and zero otherwise. Configured NULL thresholds are not replaced with zero.

The standard-plan threshold algorithm joins LOAN_PAYMENT_PLAN to LOAN_ACC_TYPES_PR by ACC_TYPE. It selects open, payment-plan-enabled rows with positive PAYMENT_AMOUNT minus NVL(PAID_AMOUNT,0), dated on or before P_DATE. It calculates the cumulative outstanding sum by document in ascending PLAN_DATE order using a ROWS window. The returned date is the earliest date where the cumulative sum is strictly greater than the relevant threshold. The first overdue row is therefore not necessarily the returned date. A threshold of 20 with installments of 10 on 1 June and 15 on 5 June yields 5 June once both are eligible. Equality with the threshold is insufficient. No qualifying threshold crossing yields NULL.

If WITH_TRANCHE_INFO_YN = 'Y', call LOAN_TRANCHE_API.GET_OVD_DATE with document, account type and date; the wrapper does not forward P_CALC_MODE. Otherwise, if product IS_PEN_CALC_ON_INT = 'Y', P_ACC_TYPE = 'OVD_MAIN' and P_CALC_MODE = 'FOR_PEN_CALC', combine eligible OVD_MAIN rows with eligible OVD_INT rows for which a same-date MAIN grace-payment row exists in the same document (payment-plan-enabled). The EXISTS check does not require that principal grace row to be open. Apply the cumulative principal threshold to the combined rows. This branch precedes the ordinary reporting logic.

##### 2. Ordinary reporting path

Outside the tranche and combined penalty branches, use only the requested overdue account group's threshold-crossing date. The configuration field OVERDUE_GRACE_DAYS_TYPE is selected into a local variable but is not used in the executable decision logic.

##### 3. Maturity fallback

If P_DATE is strictly later than BITME_TAR and the computed overdue date is NULL, calculate signed outstanding debt as SUM(NVL(DEBIT,0)+NVL(DAILY_DEBIT,0)-NVL(CREDIT,0)-NVL(DAILY_CREDIT,0)) from linked payable CS_ACCOUNT rows joined to account-type configuration. OVD_MAIN uses MAIN, MAIN_TRS and OVD_MAIN groups; OVD_INT uses COM, INT, INT_TRS and OVD_INT. If the signed total is positive, return maturity as the overdue date. Zero, negative or NULL debt does not activate the fallback. There is no fallback on maturity day itself.

##### 4. Version comparison

| Behavior | GET_OVD_DATE_OLD | GET_OVD_DATE |
|---|---|---|
| Cumulative strict threshold | Yes | Yes |
| Eligible overdue interest combined for principal penalty mode | Yes | Yes |
| Tranche dispatch and maturity fallback | Yes | Yes |
| Product 50001 zero-balance early return | No | Yes |
| Grace-mode-dependent GREATEST of principal/requested group dates | No | Yes |

For example, with an interest threshold-crossing date of 3 June and a principal crossing of 7 June under INDIVIDUAL mode, the old ordinary interest path returns 3 June while the new one returns 7 June, assuming no earlier guard or tranche dispatch applies.

##### 5. Effects and errors

The method is read-only in its direct implementation. It has no local exception handler or explicit transaction control. Invalid non-NULL mode invokes R; lookup errors and dependent exceptions can propagate. See [get_ovd_date](#get-ovd-date) for the current implementation.

**Source reference:** supplied LOAN_API Body, lines 4260–4389; Specification, lines 260–263.

**Signature**

```sql
Function get_ovd_date_old(p_doc_no   varchar2,
                        p_acc_type varchar2,
                        p_date     date default glbl.getsysdate,
                        p_calc_mode varchar2 default 'DEFAULT') return date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_acc_type` | IN | Overdue account group, normally OVD_MAIN or OVD_INT |
| `p_date` | IN | Inclusive plan cutoff and reference date for maturity fallback |
| `p_calc_mode` | IN | DEFAULT reporting or FOR_PEN_CALC combined penalty selection |

**Returns:** DATE of threshold crossing, delegated tranche date, maturity fallback or NULL.

**Dependencies:** KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, LOAN_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, CS_ACCOUNT, LOAN_TRANCHE_API. See [Dependency register](dependencies.md).

**Errors:** Invalid non-NULL calculation mode invokes R; lookup errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-delinquency-and-status)

---

<a id="domain-limits-tranches-and-overdrafts"></a>
## Limits, tranches and overdrafts

**Responsibility:** Evaluates credit limits, creates tranches, and processes overdraft contracts.

[↑ API Index](#api-index)

### Procedures

<a id="evaluate-limit-amount"></a>
#### evaluate_limit_amount

**Type:** Procedure

**Description**

Reconciles the credit-limit account balance with the available limit calculated for each qualifying credit-line or card-line contract. It posts the difference to accounting and records the operation in loan history.

##### 1. Contract selection

The cursor selects contracts from KRD_TEKLIF_DETAY joined to CS_ACCOUNT by customer account number and limit-account subnumber. Eligible contracts have KREDIT_KHAT in (KX, KK), LOAN_STATUS = 'NORM', KDATE IS NULL, a matching optional document number and a branch within the supplied bounds. NULL bounds fall back to 0 and 99999999 in the cursor; the declared upper-bound default is 999999999. The card expiry date is retrieved from CARDS_ALL but its filter is commented out, so expiry does not restrict this cursor.

##### 2. Available-limit calculation

The amount of used principal depends on KHAT_TIP:

- For KHAT_TIP = 2 (non-revolving according to the source comment), sum MAIN_AMOUNT from LOAN_OPERATION_HISTORY for TRANCHE and MIGRATION_MAIN operations whose TRN_TYPE is not D.
- Otherwise, sum the absolute net debit/credit balances of CS_ACCOUNT rows linked to the same loan document and having account type MAIN or OVD_MAIN.

The new available limit is zero when the loan has an active category 667 (CATEGORY_END_DATE IS NULL) or its end date is on or before GLBL.GETSYSDATE. Otherwise it is:

`ROUND(GREATEST(NVL(offer amount,0) + NVL(increases,0) - NVL(decreases,0) - NVL(used principal,0), 0), 2)`

The existing limit is the signed net credit-minus-debit balance, including daily movements. The difference is existing limit minus newly calculated limit. Only nonzero differences enter the posting loop.

Example: offer 10,000, increase 500, decrease 200, used principal 3,000 gives an available limit of 7,300. If the existing limit is 7,000, the difference is -300 and the limit account must increase by 300.

##### 3. Accounting directions

The counter-account is obtained from GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_PASSIVE_ACC'); its subnumber is currency ID + 9000. Both sides use the loan branch and the absolute difference. The customer limit account uses the customer number and limit-account subnumber.

| Difference | Debit | Credit |
|---|---|---|
| Negative | Counter-account | Customer limit account |
| Positive | Customer limit account | Counter-account |

The transaction caller is resolved through GET_TRN_CALLER_ID('LIMIT_EVALUATION'), and the description through LOAN_REPORT_API.GET_LOAN_MESSAGE('LOAN_API_LIM_EVAL').

##### 4. Posting and history

For each selected contract, the procedure clears additional-data state and resets the entry list, constructs the balanced entry pair, obtains a transaction identifier through TRN_BROKER.GET_ID, and invokes DO_JOURNAL_ENTRY with POST and EOD flag Y. If the caller transaction ID is supplied, it is recorded under CALLER_TX_FID. The routine finalizes the additional information with document and offer identifiers and creates history with operation type LIMIT_EVALUATION, transaction type I and the logical business date.

##### 5. Transaction boundaries and errors

The method explicitly commits after each processed contract only when both P_CALLER_TX_FID and P_DOC_NO are NULL. Single-contract or caller-linked processing has no explicit commit in this method. The inner exception handler passes the document number and SQLERRM to R; it contains no explicit rollback. Whether execution continues after R depends on that helper's behavior, which is not established here.

**Source reference:** supplied LOAN_API Body, lines 179–330; Specification, lines 82–85.

**Signature**

```sql
procedure evaluate_limit_amount(p_min_id        number default 0,
                                  p_max_id        number default 999999999,
                                  p_doc_no        in varchar2,
                                  p_caller_tx_fid in number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Lower branch-number filter bound |
| `p_max_id` | IN | Upper branch-number filter bound |
| `p_doc_no` | IN | Loan document identifier |
| `p_caller_tx_fid` | IN | Optional originating transaction identifier |

**Dependencies:** `LOAN_REPORT_API`, `GLBL_HESAP` · [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-limits-tranches-and-overdrafts)

---

<a id="do-create-tranche"></a>
#### do_create_tranche

**Type:** Procedure

**Description**

Provides a common entry point for creating or deleting a tranche through either the tranche-aware package or the standard KRD2204 execution workflow. It also establishes the transaction identifier used by the selected processing path.

##### 1. Transaction context and operation selection

The local transaction identifier is initialized with NVL(P_TX_FID, TRN_BROKER.GET_ID), then assigned to the IN OUT parameter P_TX_FID before validating the requested operation. The supported operation codes are exactly CREATE and DELETE; the routine does not normalize their case.

##### 2. CREATE: resolve the loan and select the processing path

Creation requires non-NULL P_CONTRACT_NO and P_TRANCHE_AMOUNT. The procedure selects the loan record from KRD_TEKLIF_DETAY using MUKAVELE_NO (contract number, not SENED_NO). Any lookup exception is reported through R. There is no direct positive-amount validation in this wrapper.

When WITH_TRANCHE_INFO_YN = 'Y', it delegates to LOAN_TRANCHE_API.DO_CREATE_TRANCHE, forwarding all seven parameters, including tranche type, term, commission/interest amount and IN OUT transaction ID. It immediately returns after this call; the standard KRD2204 path is not executed.

##### 3. CREATE: standard loan execution path

For other values of WITH_TRANCHE_INFO_YN, set KRD2204_0_API.G_CALLER to OAPI and G_TXFID to the local transaction ID. Call APEX_KRD2204_0_API_P.INS_KRD2204_0 with these settings:

| Input | Value or source |
|---|---|
| Operation | TRANCHE |
| Document and memorandum | SENED_NO and MEMORANDUM_ID from the loan |
| Allocation type | 1 |
| Transaction amount | NVL(P_TRANCHE_AMOUNT,0) |
| Tranche type and term | NULL |
| Commission amount / commission schedule | 0 / N |
| State / EOD transaction | I / N |
| Has schedule update type | N |

P_TRANCHE_TYPE, P_TRACNHE_TERM and P_INT_COM_AMOUNT are not forwarded to the standard insertion path. The newly generated FID from APEX_KRD2204_0_COLL_P.G_NEW_FID is assigned to KRD2204_0_API.G_FID.

Next, call KRD2204_0_API.UPDATE_PAYMENT_PLAN using the TRANCHE operation, loan document number, transaction amount and the loan's configured SCHEDULE_UPDATE_TYPE. Call KRD2204_0_API.JUSTDOIT with VALIDATE before the final execution call.

##### 4. DELETE: existing transaction lookup

For DELETE, retrieve TRN_ID from GLBL_TRANSACTION by the local transaction FID. Pass the resulting TRN_ID to APEX_KRD2204_0_API_P.DEL_KRD2204_0 as P_FID. This branch does not select the loan by contract number or explicitly dispatch according to WITH_TRANCHE_INFO_YN. A valid existing transaction identifier is therefore necessary for the intended deletion.

Both the standard CREATE branch and DELETE branch conclude by calling KRD2204_0_API.JUSTDOIT with the local transaction FID.

##### 5. Effects, errors and implementation limits

There is no explicit COMMIT or ROLLBACK in this wrapper. The called packages determine actual tranche records, payment-plan changes, validation, accounting and transaction effects. On an exception the outer handler assigns the local transaction identifier to P_TX_FID and invokes R with SQLERRM; propagation to the caller depends on Oracle IN OUT semantics and the helper's behavior.

The supplied body declares L_LOAN_TRANCHE_LIST twice in the same declaration block. This is a source-review finding; compilation has not been verified. No source correction is implied by this documentation.

**Source reference:** supplied LOAN_API Body, lines 8955–9050; Specification, lines 158–164.

**Signature**

```sql
procedure do_create_tranche(p_contract_no    varchar2,
                              p_tranche_type   varchar2 default null,
                              p_tracnhe_term   varchar2 default null,
                              p_tranche_amount number,
                              p_int_com_amount number default null,
                              p_trn_type       in varchar2,
                              p_tx_fid         in out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_contract_no` | IN | Contract number matched against KRD_TEKLIF_DETAY.MUKAVELE_NO during CREATE |
| `p_tranche_type` | IN | Optional tranche type forwarded only in the tranche-aware CREATE path |
| `p_tracnhe_term` | IN | Optional tranche term; original source spelling retained; forwarded in tranche-aware path |
| `p_tranche_amount` | IN | Requested tranche amount; required for CREATE |
| `p_int_com_amount` | IN | Optional amount forwarded in tranche-aware path; standard insertion sets commission to zero |
| `p_trn_type` | IN | CREATE or DELETE (case-sensitive) |
| `p_tx_fid` | IN OUT | Existing or generated transaction FID; assigned before dispatch |

**Dependencies:** TRN_BROKER, LOAN_TRANCHE_API, KRD2204_0_API, APEX_KRD2204_0_API_P, APEX_KRD2204_0_COLL_P; [Dependency register](dependencies.md).

**Errors:** Missing CREATE inputs, loan or transaction lookup failure, invalid operation and dependent-operation exceptions invoke R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-limits-tranches-and-overdrafts)

---

<a id="create-overdrafts"></a>
#### create_overdrafts

**Type:** Procedure

**Description**

Processes card-linked overdraft accounts for selected customers and branches. Both supported modes reconcile existing overdrafts and restore old card-account identifiers after closure; CREATE_OVERDRAFT additionally creates new one-month overdraft contracts, transfers balances and relinks card records.

##### 1. Mode and processing scope

Use GLBL.GETSYSDATE as the business date; NULL branch bounds default to 1 and 999999. Resolve transaction caller CREATE_OVERDRAFT during declaration-time initialization even for CLOSE_LOAN. A non-NULL operation code outside CREATE_OVERDRAFT and CLOSE_LOAN invokes R. NULL does not enter either processing block.

| Mode | Existing overdraft reconciliation | New overdraft creation |
|---|---|---|
| CREATE_OVERDRAFT | Yes | Yes |
| CLOSE_LOAN | Yes | No |

The name CLOSE_LOAN does not imply that this procedure itself settles and closes every active overdraft: its first block acts on existing account status and balances.

##### 2. Select existing linked overdrafts

Join KRD_TEKLIF_DETAY to CARDS_ALL by customer and current loan account number, then CS_ACCOUNT by that customer and loan subaccount. Require KREDIT_KHAT = OV, card IS_DCS in (D,S), non-NULL ACCOUNT_SUB_25, optional customer match and contract branch within bounds. Three hardcoded original-account prefix exclusions are present in both selection paths. They are treated here as source-defined exclusions; their bank-specific meaning is not established.

Calculate signed balance B = NVL(DEBIT,0) + NVL(DAILY_DEBIT,0) - NVL(CREDIT,0) - NVL(DAILY_CREDIT,0). There is no contract KDATE filter in this cursor.

##### 3. Restore identifiers after closed overdraft

If the current overdraft account has a non-NULL closure date and B = 0, request reopening of the previous ACCOUNT_SUB_25 through GLBL_HESAP.HESAPNO_AC. The returned PRESULT is not explicitly checked. Move original account and IBAN values from the existing account into its COMPASSACCOUNT/COMPASSIBAN fields, clear ORJ_ACCOUNT and ORJ_IBAN and set CLOSED_TYPE = OVERDRAFT. That UPDATE matches customer and original account identifier, not explicitly the loan document or subaccount.

Restore the selected original account/IBAN onto the customer's old subaccount and clear its CLOSED_TYPE. Clear CARDS_ALL.LOAN_ACCOUNT_NO for the customer and old subaccount, then COMMIT. Account/IBAN updates for all related loan accounts are commented out and are not active in this restoration branch.

If instead the overdraft account is open and its TEKLIF_TUTAR is below B, update only KRD_TEKLIF_DETAY.TEKLIF_TUTAR to B. The formerly paired payment-plan update is commented out. Call DO_PLAN_CONTROL for every selected existing overdraft regardless of which branch ran. Restoration commits before that control; the offer-increase path has no explicit commit at that point.

##### 4. Select accounts needing a new overdraft (CREATE_OVERDRAFT only)

Join CARDS_ALL to the old ACCOUNT_SUB_25 record in CS_ACCOUNT; left join KRD_TEKLIF_DETAY by customer and old subaccount. Require optional customer match, account branch within range, IS_DCS D/S, the source-defined account-prefix restrictions, no joined SENED_NO, and B != 0. The active predicate does not require a positive debit balance; either nonzero sign can qualify. The card close-date filter is commented out. A hardcoded customer exclusion and a matching EOD_PROGRAMS_EXCEPTION record with OPER_TABLE = CO also exclude candidates. The exclusion's customer identifier is not reproduced here.

Select product 50039 when CS_ACCOUNT.CREATED_BY is 9001 or 98; otherwise use 50040. Pass ABS(B) as the new contract amount.

##### 5. Private contract creation workflow

Call CREATE_OVERDRAFT_LOANS with product, branch, customer, currency, old subaccount, payment account and business date. The private helper:

1. Allocates a transaction FID and obtains an offer ID using GET_OFFER_ID (its counter allocation is autonomous). Creates the KRD2201 offer header and document identifier offer ID + S01.
2. Sets maturity to ADD_MONTHS(begin date,1); requires the configured product to have KREDIT_TIP = OV and reads schedule-update/payment-order settings.
3. Generates the contract number with GET_NEW_OV_CONT_NO using the old subaccount.
4. Inserts KRD2201_1X, KRD2201_1 and KRD2201_1Y information with state I, loan status NORM, rate and delay rate zero, KHAT_TIP 2, automatic-payment flag E, term one month and configured AUTO_PAYMENT_TYPE/PYM_ORDER_TYPE. The extended interest-convention expression NVL('30/360', configured value) always selects the non-NULL literal.
5. Creates the KRD2201 schedule header with schedule number 7, both first payment dates at maturity, one-month periods, zero interest and 30/360 convention. Calls CREATE_SCHEDULE and copies the document's temporary rows into KRD2201_4, in date order, with sequential payment numbers.
6. Calls KRD2201_0_API.JUSTDOIT for VALIDATE and then normal execution. The explicit STARTTX call is commented out. Looks up exactly one MAIN account for the new document and returns its subaccount, the document and the original creation transaction FID.

The helper wraps failures in an application error -20001 with customer and SQLERRM/backtrace. Its delegated KRD2201 service determines actual contract/account persistence. The helper contains no explicit commit except autonomous behavior of called routines.

##### 6. Transfer existing balance and record history

For each new contract, reset the journal collection and build one entry for ABS(B): debit the newly created MAIN subaccount and credit the original ACCOUNT_SUB_25, both in the card branch/customer. Pass NULL explicit local amounts and segment overrides; description is EOD zamani OV-in yaradilmasi. Use DO_JOURNAL_ENTRY with POST and EOD flag Y and a separate transaction FID from the contract creation FID.

Update the matching OV contract's KR_STATUS to B, returning SENED_NO. Create I-mode history for CREATE_OVERDRAFT with EOD_SOD = E and CALLER_TX_FID equal to the private helper's creation transaction. This association enables later linked-operation handling. No plan-amount redistribution occurs directly in this public journal branch.

Illustration: a selected old account with signed balance +150 or -150 is passed to contract creation with offer 150 and the journal request debits the new account by 150 and credits the old account by 150. This describes the literal ABS-based direction, not proof of suitability of a negative-balance candidate.

##### 7. Card balance comparison and original-account migration

If a contract exists for the returned document, query IBS.API_VISTA.P2P_TRANS_VALUE using the card RBS number. If that result >= the original signed B, append T to PRODUCT_SYMBOL and insert customer, new account, old balance and returned card balance into TEMP_CARD_BALANCE. The comparison uses the signed original balance, not ABS(B).

Request closure of the old subaccount through GLBL_HESAP.HESAPNO_KAPA (returned result not explicitly checked). Save its original account and IBAN in COMPASS fields, clear the original identifiers and set CLOSED_TYPE = OVERDRAFT. Assign the old original account/IBAN to the new loan account. For other accounts linked to the same new loan with NULL ORJ_ACCOUNT, assign identifiers using the source's substring concatenation: existing account prefix of 7 characters plus original suffix beginning at character 8 (length 15), and existing IBAN prefix of 8 plus original suffix beginning at character 9 (length 22), then TRIM.

Update CARDS_ALL.LOAN_ACCOUNT_NO for that customer and old subaccount to the new loan subaccount. COMMIT after completing these steps. The actual identifier uniqueness, external card balance semantics and account-service effects are not established by this source alone.

##### 8. Transaction scope and failure handling

The two candidate loops have separate per-row WHEN OTHERS handlers invoking R with document or customer context. There is no explicit ROLLBACK or batch-error table handling in this wrapper. Existing-account restoration and completed new-account migration commit per selected record, while other paths do not have an unconditional end-of-loop commit. The helper's autonomous offer/log allocations may survive caller rollback. If an error propagates, earlier committed records remain committed.

This method coordinates card links, contracts, account identities and accounting; it does not establish that any external service succeeded merely because its returned status was not inspected. No production execution is claimed.

**Source reference:** Body lines 11963–12279; private CREATE_OVERDRAFT_LOANS immediately preceding it (approximately lines 11640–11962).

**Signature**

```sql
procedure create_overdrafts(p_customer in number default null,
                              p_min_id   in number default null,
                              p_max_id   in number default null, 
                              p_oper_type in varchar2 default 'CREATE_OVERDRAFT');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_customer` | IN | Optional exact customer filter |
| `p_min_id` | IN | Inclusive lower branch bound; NULL becomes 1 |
| `p_max_id` | IN | Inclusive upper branch bound; NULL becomes 999999 |
| `p_oper_type` | IN | CREATE_OVERDRAFT runs reconciliation plus creation; CLOSE_LOAN runs reconciliation only |

**Dependencies:** KRD_TEKLIF_DETAY, CARDS_ALL, CS_ACCOUNT, EOD_PROGRAMS_EXCEPTION, TEMP_CARD_BALANCE, PKRD_TURKOD_PR, GLBL_HESAP, IBS.API_VISTA, TRN_BROKER, OAPI_CUSTOMER, APEX_KRD2201 APIs and KRD2201_0_API; [get_offer_id](#get-offer-id), [get_new_ov_cont_no](#get-new-ov-cont-no), [create_schedule](#create-schedule), [do_journal_entry](#do-journal-entry), [create_loan_history](#create-loan-history), [do_plan_control](#do-plan-control). See [Dependency register](dependencies.md).

**Errors:** Invalid non-NULL mode invokes R; per-candidate errors invoke R with context; private contract helper wraps errors as -20001. No explicit rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-limits-tranches-and-overdrafts)

---

### Functions

<a id="get-new-ov-cont-no"></a>
#### get_new_ov_cont_no

**Type:** Function

**Description**

Constructs an overdraft contract number using a substring of the customer's original account identifier, the number of existing matching contract numbers and the supplied branch number. It does not reserve or persist the returned identifier.

##### 1. Extract the account-derived prefix

SELECT SUBSTR(CS_ACCOUNT.ORJ_ACCOUNT,8,11) INTO a VARCHAR2(50) variable using ACCOUNT_NO = P_CUST_NO and ACCOUNT_SUB = P_ACC. P_BRANCH_NO is not part of this lookup. Exactly one row must match. NO_DATA_FOUND invokes R with the customer-account-not-found message; other lookup errors invoke R with a customer-data error.

##### 2. Count existing identifiers

SELECT COUNT(*) + 1 from KRD_TEKLIF_DETAY where SUBSTR(MUKAVELE_NO,1,11) LIKE extracted prefix || '%'. No customer, branch, loan status, product or closure filter applies. The suffix uses the row count, not the maximum existing suffix. If the extracted prefix is NULL, Oracle concatenation can produce the pattern %, broadening the count to non-NULL matching contract numbers.

##### 3. Format the result

Return prefix || '_0' || count || '_' || P_BRANCH_NO. For illustration, if the extracted prefix is 12345678901, two records match and the branch is 801, the result is 12345678901_03_801. The literal 0 is always added; there is no LPAD to a fixed sequence width, so count 10 produces the segment 010.

##### 4. Concurrency and effects

No direct DML, locking, reservation, COMMIT or ROLLBACK occurs. Two concurrent callers can derive the same count, and deleted or nonconsecutive suffixes can cause reuse. Uniqueness depends on surrounding constraints and contract creation. The result is returned in a VARCHAR2(50) local buffer. This contrasts with [get_offer_id](#get-offer-id), which updates a persisted counter.

**Source reference:** Body lines 12281–12312.

**Signature**

```sql
function get_new_ov_cont_no(p_branch_no in number,
                              p_cust_no   in number,
                              p_acc       in number) return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_no` | IN | Branch number appended to the identifier; not an account lookup filter |
| `p_cust_no` | IN | Customer/account number matched against CS_ACCOUNT.ACCOUNT_NO |
| `p_acc` | IN | Original account subnumber used to extract the account identifier prefix |

**Returns:** VARCHAR2 constructed contract identifier; no reservation or uniqueness guarantee.

**Dependencies:** CS_ACCOUNT, KRD_TEKLIF_DETAY; [create_overdrafts](#create-overdrafts). See [Dependency register](dependencies.md).

**Errors:** Missing account invokes R; other account lookup failures invoke R with a customer-data error. Count/formatting errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-limits-tranches-and-overdrafts)

---

<a id="domain-accounting-and-audit"></a>
## Accounting and audit

**Responsibility:** Creates accounting postings and retrieves accounting mappings and journal information.

[↑ API Index](#api-index)

### Procedures

<a id="table-log-operation"></a>
#### table_log_operation

**Type:** Procedure

**Description**

Captures before-change snapshots of supported loan tables and restores them during operation reversal. It combines persistent snapshot DML with the package's in-memory audit metadata.

##### 1. Preconditions and workspace registration

P_TX_FID and P_DOC_NO must not be NULL. Supported operation codes are LOGGING and RESTORING (exact values). The NOT IN test does not explicitly reject NULL. LOGGING requires G_ADDITIONAL_INFO_STATE to be CLEAR or INIT; otherwise the state is reset to NULL and R is invoked. The table name is then registered at G_TABLE_LOGS(G_TABLE_LOGS.COUNT), before the table-specific branch. This routine does not change the state to INIT.

RESTORING does not perform the logging-state check or register a new snapshot.

##### 2. Snapshot and restoration routing

| Source table | Snapshot table | LOGGING removes previous snapshot by | RESTORING selects snapshot by |
|---|---|---|---|
| LOAN_PAYMENT_PLAN | LOAN_PAYMENT_PLAN_LOG | TX_FID | TX_FID |
| LOAN_FLOW_RATIO_INFO | LOAN_FLOW_RATIO_INFO_LOG | TX_FID | TX_FID |
| LOAN_STOP_RATIO_INFO | LOAN_STOP_RATIO_INFO_LOG | TX_FID | TX_FID |
| LOAN_CATEGORY | LOAN_CATEGORY_TEMP | DOC_NO | DOC_NO and OP_TX_FID |
| KRD_KOM_PLAN_DETAY | KRD_KOM_PLAN_DETAY_LOG | LOG_TX_FID | SENED_NO and LOG_TX_FID |

The first three snapshot inserts copy all rows for the document with the supplied transaction FID prepended. The commission branch similarly copies all columns for SENED_NO with LOG_TX_FID prepended. Category logging instead copies explicitly listed fields, replacing OP_TX_FID with the current transaction FID.

##### 3. Restoration semantics by table

Every restoring branch deletes current rows for the supplied document before reinserting the snapshot. The first three branches filter the snapshot by FID alone, not additionally by document. Accordingly the transaction-to-document association must be correct.

- LOAN_PAYMENT_PLAN restores document, dates, account type, scheduled/paid/remaining amounts, closed status, schedule-update type and grace flag. PAID_AMOUNT is normalized through NVL(...,0); FID is not explicitly restored.
- LOAN_FLOW_RATIO_INFO restores FK_ID, dates, interest/penalty ratios and document; FID is not explicitly inserted.
- LOAN_STOP_RATIO_INFO restores document, date interval, account group and calculation-in-stop flag.
- LOAN_CATEGORY restores category/subcategory, FK_ID, dates, operation and decision, using the reversal FID as OP_TX_FID. FID is not explicitly restored.
- KRD_KOM_PLAN_DETAY restores the explicitly listed commission schedule fields, including original FID and TX_FID.

The explicit target-column lists are not necessarily full-row identity restoration. Defaults, triggers and omitted fields depend on the database schema.

##### 4. Operational example and scope

Suppose an operation logs two existing payment-plan rows under one FID, then replaces the schedule with three rows. Restoring with that document and FID deletes the three current rows and reinserts the two saved rows. If no snapshot exists, the delete still executes and the INSERT SELECT inserts nothing. There is no explicit snapshot-existence or affected-row check.

Repeated logging of the same table/FID replaces the previous snapshot, rather than preserving a series of intermediate states. Category logging replaces the document's previous temporary snapshot even when its FID differs. These are important differences for callers assembling multi-step operations.

##### 5. Integration and transaction control

FINALIZE_ADDTIONAL_PROCESS serializes registered table names into the LOGGING JSON array; REVERSE_UPDATE reads that array and invokes this method with RESTORING. Unknown table names invoke R with the supported-table list. No direct COMMIT, ROLLBACK or exception handler is present; the caller must maintain transaction consistency between snapshot, mutation and restoration.

**Source reference:** supplied LOAN_API Body lines 4950–5179; Specification lines 314–317.

**Signature**

```sql
procedure table_log_operation(p_doc_no     in varchar2,
                                p_table_name in varchar2,
                                p_tx_fid     in number,
                                p_oper_type  in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier |
| `p_table_name` | IN | Exact supported source-table name (see routing table) |
| `p_tx_fid` | IN | Operation identifier used for snapshot association and restoration |
| `p_oper_type` | IN | LOGGING captures current rows; RESTORING replaces current rows from snapshot |

**Dependencies:** LOAN_PAYMENT_PLAN, LOAN_FLOW_RATIO_INFO, LOAN_STOP_RATIO_INFO, LOAN_CATEGORY, KRD_KOM_PLAN_DETAY and their snapshot tables; [finalize_addtional_process](#finalize-addtional-process), [reverse_update](#reverse-update). See [Dependency register](dependencies.md).

**Errors:** Missing document/FID, invalid non-NULL mode, invalid logging state or unsupported table invokes R; SQL failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="do-journal-entry"></a>
#### do_journal_entry

**Type:** Procedure

**Description**

Creates journal entries from a supplied debit/credit collection and optionally posts them. It also supports expense-only processing when linked expense log rows exist.

##### 1. Entry gate and transaction identity

If P_TX_FID is supplied, count SS_MUH1201_0_LOG rows with that FID and a non-NULL C_FK_ID or E_FK_ID. Processing starts only if the entry collection has elements or the expense count is positive. Otherwise the method does nothing, including no mode validation or FID generation.

Inside the gate, CREATE and POST are accepted modes; other non-NULL values invoke R. Use NVL(P_TX_FID,TRN_BROKER.GET_ID) as the local FID. If P_IS_EOD = Y, register it through TRN_BROKER.REGISTER_EOD with the supplied caller, procedure label Loan Voucher and hardcoded branch 801. Other EOD flag values skip registration.

##### 2. Transaction details and staging

For a nonempty collection, TRN_BROKER.SETTXDETAILS receives debit and credit branch/account/subaccount, debit foreign/local amounts and debit description from element 1. P_CCY is NULL and P_BOOK_ID is LOAN. For an expense-only request, supply only FID, NULL currency and book.

Delete all ENTRIES_LIST_TAB rows for the local FID. Insert collection rows with the FID and GLBL.GETSYSDATE when NVL(DR_AMOUNT,0) + NVL(CR_AMOUNT,0) is nonzero. The test is a sum, not a check that debit and credit are independently nonzero or equal. The method does not explicitly validate balanced entries or positive amounts.

##### 3. Local-currency conversion

Construct SQL over the staged rows, projecting debit and credit fields separately. For each side the local amount expression is:

`GREATEST(NVL(explicit local amount, ROUND(foreign amount × exchange rate,2)),0.01)`

The rate is obtained through GLBL_FUNCTIONS.GUN_KUR_BUL for the staged transaction date and the account currency from GLBL_HESAP.GET_ACC_CUR, using TCMB and DA selectors. A supplied local amount takes precedence over the calculated amount but still passes through the minimum 0.01 rule. A NULL result after NVL remains NULL under GREATEST.

For example, assuming a rate of 1.70 and foreign amount 100, an unspecified local amount becomes 170.00. A supplied local amount of 169.00 is used instead. A non-NULL calculated or supplied value below 0.01 becomes 0.01. Debit and credit are treated independently.

##### 4. Journal creation and posting

Print the generated SQL via DBMS_OUTPUT and call PA_API#.CREATE_J_WSQL with the FID, SQL, transaction-number variable D_SIRA and LOAN book.

| Mode / condition | Action after journal creation |
|---|---|
| CREATE | No explicit POST_JOURNAL call |
| POST and D_SIRA != -1 | MM_ACCOUNTING#.POST_JOURNAL with P_CONTROL = 0 |
| POST and D_SIRA = -1 (or NULL comparison) | Skip explicit posting |

When posting is called, L_ERR = 0 sets transaction state CLOSED; otherwise set ERR, including NULL. The procedure does not explicitly raise an application error solely because L_ERR is nonzero. Return the local transaction FID through P_TX_FID once processing reaches the end of the gate.

##### 5. Transaction and dependency boundaries

The method directly deletes/inserts staging rows but does not explicitly commit or roll back. Journal validation, journal-line creation, posting effects and any internal transaction handling are delegated to the accounting and broker packages. A nonempty collection with only filtered-out rows still reaches journal creation. There is no local exception handler; downstream exceptions propagate.

**Source reference:** supplied Body lines 4441–4558; Specification lines 319–323.

**Signature**

```sql
Procedure do_journal_entry(p_entries_list  g_entries_list_tab,
                             p_trn_caller_id in number,
                             p_tx_fid        in out number,
                             p_trn_type      in varchar2,
                             p_is_eod        in varchar2 default 'Y');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_entries_list` | IN | Debit/credit record collection; first element provides transaction summary |
| `p_trn_caller_id` | IN | Caller identifier passed to EOD registration |
| `p_tx_fid` | IN OUT | Existing or newly generated transaction FID, returned after processing |
| `p_trn_type` | IN | CREATE creates journal; POST also attempts posting |
| `p_is_eod` | IN | Y registers EOD transaction; defaults to Y |

**Dependencies:** SS_MUH1201_0_LOG, ENTRIES_LIST_TAB, TRN_BROKER, GLBL, GLBL_FUNCTIONS, GLBL_HESAP, PA_API#, MM_ACCOUNTING#, DBMS_OUTPUT. See [Dependency register](dependencies.md).

**Errors:** Invalid non-NULL mode invokes R inside processing gate; posting error sets ERR; dependent exceptions propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="create-journal-entries"></a>
#### create_journal_entries

**Type:** Procedure

**Description**

Transforms configured loan-operation query results into debit/credit journal records and delegates journal creation or posting to DO_JOURNAL_ENTRY. The voucher definition is metadata-driven rather than hardcoded for every operation.

##### 1. Resolve operation definition and execute voucher query

Select exactly one LOAN_OPERATION_DESC row by P_OPER_TYPE. Missing, duplicate and other lookup errors invoke distinct R messages. If VOUCHER_QUERY is NULL, the entire voucher-processing branch is skipped, including expense-only checks.

Otherwise uppercase the complete configured SQL text and replace every literal :TX_FID occurrence with P_TX_FID. This is textual replacement, not bind execution, and also uppercases string literals in the configured SQL. Pass the resulting query and QUERY_RESULT_TYPE to GET_VOUCHER_DATA_FROM_QUERY.

##### 2. Select voucher templates per result group

For every returned group record, read LOAN_OPERATION_VOUCHER rows matching the operation and exact GROUP_CODE, ordered by SEQUENCE_ID. Reset the journal-entry record for each template. A group with no matching template invokes R, even if no journal would otherwise be required.

##### 3. Map query columns into debit and credit fields

For each column returned by the group, uppercase its name and compare it to each configured voucher-field value (also uppercased). Matching names populate the respective record fields: branch, account, subaccount, amount, local-currency amount, customer type, period, product and description, separately for debit and credit.

This is column-name mapping, not evaluation of arbitrary expressions in these mapping fields. Unmatched fields remain NULL. Numeric fields receive text via implicit conversion. A conversion or assignment error invokes R with column name, value and SQLERRM.

##### 4. Conditional voucher creation

For each template, uppercase REQUIREMENT and repeatedly replace occurrences of each query column name with its value. VARCHAR2 values are surrounded with single quotes; other column types use the returned textual representation. Replacement is not token-aware or bind-based and does not escape embedded quotes in text. Configured queries and requirements must therefore be trusted and reviewed for valid syntax and value handling.

Execute a dynamic PL/SQL block that evaluates the resulting condition, defaulting a NULL requirement to 1=1, and returns Y or N through an OUT bind. Append the journal record only if Y. A false or NULL condition takes the N branch. Requirement evaluation failures invoke R with the rendered condition.

Illustration: a template mapping DR_AMOUNT and CR_AMOUNT to a returned AMOUNT column of 125, with requirement AMOUNT > 0, creates a record carrying 125 on both sides when all other required fields are mapped. With amount zero, that requirement skips the record. No independent balancing validation is implemented here.

##### 5. Expense-only path and dispatch

If no records were appended and the original FID is non-NULL, count linked expense log rows in SS_MUH1201_0_LOG where C_FK_ID or E_FK_ID is non-NULL. If either journal records or qualifying expenses exist, call DO_JOURNAL_ENTRY with the built collection, operation's TRN_CALLER, local FID, supplied mode and operation's IS_EOD_OPER_YN.

The generated or changed local FID is not returned through P_TX_FID because that parameter is IN. A template can exist while all requirements evaluate false; that is not the missing-template error.

##### 6. Error and transaction handling

The outer WHEN OTHERS invokes R with the operation code and SQLERRM. There is no explicit COMMIT or ROLLBACK and no direct journal-table DML in this wrapper; posting and staging occur in the delegated method. A NULL voucher query is a no-op regardless of expense records.

**Source reference:** supplied Body lines 4560–4735; Specification lines 325–327.

**Signature**

```sql
procedure create_journal_entries(p_oper_type in varchar2,
                                   p_tx_fid    in number,
                                   p_trn_type  in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Exact configured loan operation determining query, templates and transaction caller |
| `p_tx_fid` | IN | Input transaction FID substituted into configured SQL; local changes not returned |
| `p_trn_type` | IN | Journal processing mode forwarded to DO_JOURNAL_ENTRY |

**Dependencies:** LOAN_OPERATION_DESC, LOAN_OPERATION_VOUCHER, SS_MUH1201_0_LOG, dynamic PL/SQL; [get_voucher_data_from_query](#get-voucher-data-from-query), [do_journal_entry](#do-journal-entry). See [Dependency register](dependencies.md).

**Errors:** Operation lookup failure, missing group template, column conversion or requirement evaluation errors invoke R; outer handler adds operation context. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="do-journal-control"></a>
#### do_journal_control

**Type:** Procedure

**Description**

Acts as a guard for a journal operation involving a specific account. The active implementation checks whether the account is linked to a loan and has an account type other than PYMT. It does not calculate or validate principal, interest or negative monetary totals.

##### 1. Account identification

Count CS_ACCOUNT records using all three exact predicates: BRANCH_ID = P_BRANCH_ID, ACCOUNT_NO = P_CUSTOMER_NO and ACCOUNT_SUB = P_ACCOUNT_SUB. Also require LOAN_DOC_NO IS NOT NULL and ACC_TYPE NOT IN ('PYMT'). No balance, closure-date, journal identifier or loan-status predicate is applied.

##### 2. Control outcome

| Matching account condition | Result |
|---|---|
| Linked to a loan, non-NULL ACC_TYPE other than PYMT | Invoke R |
| Linked to a loan, ACC_TYPE = PYMT | Not selected by the guard |
| No loan-document link | Not selected |
| NULL ACC_TYPE | Not selected by the NOT IN predicate |
| No matching account identity | No error from this guard |

A count greater than zero invokes R with the source's application message. That message appears as question marks in the supplied text, so its original wording cannot be reliably reconstructed. The exact error number and downstream behavior of R are external to this routine.

##### 3. Side effects

This procedure performs only a SELECT COUNT and conditional error call. It neither posts nor modifies journal entries, and contains no explicit COMMIT or ROLLBACK. A normal return does not establish that all other journal controls have passed.

**Source reference:** supplied LOAN_API Body lines 8487–8504.

**Signature**

```sql
procedure do_journal_control(p_branch_id   IN Number,
                               p_customer_no IN Number,
                               p_account_sub IN Number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_branch_id` | IN | Exact CS_ACCOUNT branch identifier |
| `p_customer_no` | IN | Exact CS_ACCOUNT.ACCOUNT_NO (customer/account number) |
| `p_account_sub` | IN | Exact CS_ACCOUNT.ACCOUNT_SUB |

**Dependencies:** CS_ACCOUNT, R. See [Dependency register](dependencies.md).

**Errors:** Matching loan-linked non-PYMT account invokes R; message encoding is unreadable in the supplied source. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

### Functions

<a id="get-trn-caller-id"></a>
#### get_trn_caller_id

**Type:** Function

**Description**

Resolves the transaction-caller identifier used by a configured loan operation. It provides the mapping between a business operation code and the caller value passed to transaction or accounting services.

##### 1. Lookup contract

Select TRN_CALLER from LOAN_OPERATION_DESC where OPER_TYPE equals P_OPER_TYPE. No normalization, alternative mapping, ordering or default caller is supplied. Exactly one record must match. The stored caller is returned unchanged, including NULL if the selected configuration contains NULL.

For example, EVALUATE_LIMIT_AMOUNT requests the mapping for LIMIT_EVALUATION before constructing its journal entries. This function resolves that caller identifier; it does not itself allocate a transaction FID, create a journal or authorize an operation.

##### 2. Error behavior

NO_DATA_FOUND invokes R with an operation-not-found message. Any other lookup failure, including multiple matching rows, invokes R with a general lookup message. The exception handlers contain no explicit return value. The Oracle error number depends on the external R helper. No DML or transaction control occurs.

**Source reference:** supplied LOAN_API Body, lines 2299–2314; Specification, line 182.

**Signature**

```sql
function get_trn_caller_id(p_oper_type in varchar2) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Exact business operation code matched against LOAN_OPERATION_DESC.OPER_TYPE |

**Returns:** Configured TRN_CALLER as NUMBER, including NULL when stored as NULL.

**Dependencies:** LOAN_OPERATION_DESC; [evaluate_limit_amount](#evaluate-limit-amount).

**Errors:** Missing operation mapping or another lookup failure invokes R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="get-voucher-data-from-query"></a>
#### get_voucher_data_from_query

**Type:** Function

**Description**

Converts a caller-supplied SQL result set into the package's structured voucher representation. Each returned row becomes a group containing column names, textual values and type indicators. The method does not construct journal entries itself.

##### 1. Query preparation and validation

A NULL query invokes R (the source message says "p_query can be null!" even though NULL is rejected). The supported result-type codes are SINGLE_ROW and MULTI_ROW; comparison is not normalized. The NOT IN check does not explicitly reject NULL.

The method opens a DBMS_SQL cursor, parses P_QUERY with native syntax and describes the returned columns. The query text is passed directly to DBMS_SQL.PARSE; there is no local statement-type restriction, bind-parameter interface or independent authorization check. Callers must supply trusted, authorized query text.

##### 2. Column definition and conversion

For each described column, preserve its column name and define the corresponding DBMS_SQL output variable:

| DBMS_SQL column type | Fetch variable | Returned COLUMN_TYPE |
|---|---|---|
| 2 | NUMBER | NUMBER |
| 12 | DATE | DATE |
| All other codes | VARCHAR2, length 4000 | VARCHAR2 |

After execution, each row is fetched and the temporary scalar variables are reset before every column read. Numeric values are implicitly converted to text; non-NULL dates are formatted as DD-MON-YYYY and surrounded by single quotes. Date time-of-day is discarded. The date language and numeric text conversion depend on the session's NLS settings. NULL values remain NULL. The final record fields in the package specification are VARCHAR2(100), VARCHAR2(1000) and VARCHAR2(20) for name, value and type; values exceeding these record limits can fail on assignment even though the fetch buffer is larger.

##### 3. Group assignment

SINGLE_ROW initializes each row's group code to DEFAULT; MULTI_ROW (or another value that bypasses validation) initializes it to NULL. A column whose name uppercases to GROUP_CODE overrides the initial group code, including in SINGLE_ROW mode. It is also retained in the returned column collection. A NULL final group code invokes R. Duplicate group codes are not merged or rejected: each fetched row creates one G_COL_VALUE_TAB_MAP element in fetch order.

##### 4. Result cardinality and example

A result with zero rows is rejected for either mode; SINGLE_ROW also rejects more than one row after all rows have been fetched. MULTI_ROW allows multiple rows, provided each has a non-NULL group code.

For example, a trusted SELECT returning the columns AMOUNT = 125.5 and DOC_NO = 'EXAMPLE' in SINGLE_ROW mode yields one DEFAULT group with two typed textual column values. A multi-row result with GROUP_CODE values MAIN and INT yields two separate group records. This is an illustrative structure, not a database execution result.

##### 5. Cursor lifecycle and exceptions

On normal completion the cursor is closed before result cardinality validation. WHEN OTHERS checks whether the cursor is open and closes it if necessary, invokes R with SQLERRM and then raises. No explicit COMMIT or ROLLBACK appears. Since the routine executes caller-provided SQL, the absence of direct DML in the wrapper is not a guarantee that arbitrary supplied statements have no side effects.

**Source reference:** supplied Body lines 2316–2434; Specification lines 184–186 and record definitions 29–40.

**Signature**

```sql
function get_voucher_data_from_query(p_query       in varchar2,
                                       p_result_type in varchar2)
    return g_col_value_tab_map;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_query` | IN | Trusted SQL text passed directly to DBMS_SQL.PARSE |
| `p_result_type` | IN | SINGLE_ROW (exactly one row) or MULTI_ROW (one or more grouped rows) |

**Returns:** G_COL_VALUE_TAB_MAP: one element per fetched row, with GROUP_CODE and a collection of column names, text values and type indicators.

**Dependencies:** DBMS_SQL, package types G_COL_VALUE_TAB / G_COL_VALUE_TAB_MAP. See [Dependency register](dependencies.md).

**Errors:** NULL query, invalid non-NULL result type, missing group code, empty result or multiple SINGLE_ROW records invoke R; SQL and conversion failures are caught by the cursor-cleanup handler. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="get-gl-value"></a>
#### get_gl_value

**Type:** Function

**Description**

Retrieves a named global loan configuration value. It is a general configuration accessor, not a GL account-matrix lookup despite the short GL name.

##### 1. Lookup contract

Select VALUE from LOAN_GLOBAL_PARAMETERS_PR where NAME = P_PARAMETER_NAME. Exactly one row must match. There is no UPPER, TRIM, default value or data-type conversion. The stored text is returned unchanged, including NULL.

For example, LOAN_INT_DIFF_OPERATION obtains MAX_INT_DIFF_CORR_AMOUNT through this accessor and separately converts it using GLBL.TO_NUMBER#. GET_GL_ACC_FROM_MATRIX obtains MATRIX_WITH_MAIN_PRODUCT_ID to decide whether to match the parent or direct product identifier. Numeric and flag interpretation belong to the callers.

##### 2. Errors and transaction effects

NO_DATA_FOUND, TOO_MANY_ROWS and other lookup errors have separate R messages containing the parameter name. The handlers provide no explicit fallback return. No direct DML, COMMIT or ROLLBACK is performed.

**Source reference:** supplied Body lines 2551–2571; Specification line 199.

**Signature**

```sql
function get_gl_value(p_parameter_name in varchar2) return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_parameter_name` | IN | Exact global parameter name in LOAN_GLOBAL_PARAMETERS_PR.NAME |

**Returns:** Stored VARCHAR2 configuration value, possibly NULL.

**Dependencies:** LOAN_GLOBAL_PARAMETERS_PR; [loan_int_diff_operation](#loan-int-diff-operation), [get_gl_acc_from_matrix](#get-gl-acc-from-matrix). See [Dependency register](dependencies.md).

**Errors:** Missing, duplicate or otherwise failed parameter lookup invokes R. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-accounting-and-audit)

---

<a id="domain-history-metadata-and-reversal"></a>
## History, metadata and reversal

**Responsibility:** Captures transaction metadata and loan operation history, and supports reversal of recorded changes.

[↑ API Index](#api-index)

### Procedures

<a id="clear-addtional-data"></a>
#### clear_addtional_data

**Type:** Procedure

**Description**

Initializes the session-level additional-information workspace for a new loan operation. This workspace combines JSON output, pending mapped-column changes, generated update statements and table snapshot references.

##### 1. Initialization sequence

The procedure logs the requested state through RUHA3H.LOG, calls APEX_JSON.INITIALIZE_CLOB_OUTPUT, then opens a root JSON object. It deletes every entry in G_COLUMN_UPDATES, G_UPDATE_QUERYS and G_TABLE_LOGS, regardless of the supplied state. Finally it assigns P_STATE to G_ADDITIONAL_INFO_STATE.

This is a reset of package and JSON-building state, not a rollback of database changes already made by earlier calls. Calling it while an unfinished operation is being assembled discards the pending collections. The routine does not explicitly free previous CLOB output before initializing new output.

##### 2. State contract

| State | Meaning in the surrounding implementation |
|---|---|
| CLEAR | Default initial state; accepted by tag and column registration |
| INIT | State after successful tag or column registration |
| REVERSE | Accepted by finalization; assigned by REVERSE_UPDATE after registering restoration values |
| FINISH | Assigned by finalization; accepted by history creation for I/U transactions |
| NULL | Used by CREATE_LOAN_HISTORY after extracting/freeing output |

The procedure itself accepts arbitrary P_STATE values; it performs no validation. Downstream registration accepts only CLEAR/INIT and finalization accepts CLEAR/INIT/REVERSE. These restrictions belong to the downstream routines, not to this reset.

##### 3. Lifecycle and effects

A normal mapped update starts here, registers information and changes, calls FINALIZE_ADDTIONAL_PROCESS, then CREATE_LOAN_HISTORY where required by the caller. CREATE_LOAN_HISTORY closes the root object and extracts/freezes the JSON output for its I/U insertion path. The reset does not itself persist JSON or issue DML, COMMIT or ROLLBACK. Package state is session-specific; callers sharing a session must not interleave unrelated operations in the same workspace.

**Source reference:** Body lines 1570–1583 and 5490–5511; Specification line 134.

**Signature**

```sql
procedure clear_addtional_data(p_state varchar2 default 'CLEAR');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_state` | IN | State assigned after unconditional workspace reset; defaults to CLEAR |

**Dependencies:** RUHA3H.LOG, APEX_JSON; [finalize_addtional_process](#finalize-addtional-process), [create_loan_history](#create-loan-history).

**Errors:** No explicit business validation; logging or JSON initialization errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="add-additional-group"></a>
#### add_additional_group

**Type:** Procedure

**Description**

Opens a JSON object inside the active additional-information document, allowing related tags to be represented together rather than as unrelated root properties.

##### 1. Group creation

The procedure logs the current state and calls APEX_JSON.OPEN_OBJECT(P_TAG_NAME). A non-NULL name is used for the object's property name in an enclosing object; NULL is passed directly to APEX_JSON, whose valid unnamed-object usage depends on the enclosing JSON context. The package's private ADD_ADDITIONAL_MAIN_GROUP / END_ADDITIONAL_MAIN_GROUP routines open and close arrays; those helpers are not public declarations.

##### 2. Grouping example

After initialization, opening a group named CALCULATION, registering a text tag RATE with value 12, and calling END_ADDITIONAL_GROUP builds a nested object conceptually equivalent to the fragment below:

```json
{"CALCULATION":{"RATE":"12"}}
```

This illustrates the object layout, not a complete stored history document; finalization may add OLD, NEW and LOGGING properties.

##### 3. State and effects

The method does not check or change G_ADDITIONAL_INFO_STATE, validate the tag, or close the group automatically. Callers must maintain balanced JSON nesting and use [end_additional_group](#end-additional-group) before proceeding with root-level finalization. There is no direct database access or transaction control. Logging and APEX_JSON exceptions are not locally handled.

**Source reference:** Body lines 1584–1607; Specification line 136.

**Signature**

```sql
procedure add_additional_group(p_tag_name varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tag_name` | IN | Optional name of the JSON object to open; passed unchanged to APEX_JSON |

**Dependencies:** RUHA3H.LOG, APEX_JSON.OPEN_OBJECT; [end_additional_group](#end-additional-group).

**Errors:** No explicit business validation; invalid JSON nesting or logging failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="end-additional-group"></a>
#### end_additional_group

**Type:** Procedure

**Description**

Closes the current JSON object in the additional-information output. It is the public counterpart of [add_additional_group](#add-additional-group).

##### 1. Closing behavior

The routine logs the current G_ADDITIONAL_INFO_STATE and invokes APEX_JSON.CLOSE_OBJECT. It does not take a group name; the JSON writer's nesting stack determines which object is closed. It does not close an array or automatically close all open groups.

##### 2. Usage and state

Use after completing the properties of a previously opened group. For nested groups, close them in reverse opening order. The method does not validate that a group rather than the root object is currently open and does not change the state. Incorrect nesting can leave subsequent finalization or history serialization invalid.

##### 3. Effects and errors

No direct database access, DML, COMMIT or ROLLBACK. No local exception handler; failures from logging or the JSON writer can propagate.

**Source reference:** Body lines 1608–1614; Specification line 137.

**Signature**

```sql
procedure end_additional_group;
```

**Parameters:** None.

**Dependencies:** RUHA3H.LOG, APEX_JSON.CLOSE_OBJECT; [add_additional_group](#add-additional-group).

**Errors:** No explicit business error; JSON nesting and logging errors may propagate.

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="add-additional-info-1"></a>
#### add_additional_info

**Type:** Procedure

**Description**

Registers a textual metadata value in the active JSON object for later loan operation history. This overload writes directly to the APEX_JSON output rather than registering a database column update.

##### 1. State validation

The routine logs the state, tag and supplied value. It accepts only CLEAR or INIT, using NVL(state,'X') for the check. Otherwise it resets the state to NULL and invokes R with an incomplete-usage message requiring CLEAR_ADDTIONAL_DATA before update operations.

##### 2. JSON serialization

APEX_JSON.WRITE(P_TAG_NAME, P_VALUE, TRUE) writes the property in the current open JSON object, including an explicit JSON null for NULL values. The VARCHAR2 overload treats numeric-looking values as strings; it does not convert them to numeric JSON values. The routine does not validate the tag against LOAN_HISTORY_MAPPING. For example, CALLER_TX_FID may be supplied by another loan operation as contextual metadata; this tag is later used by REVERSE_UPDATE to identify related transactions.

The successful path sets G_ADDITIONAL_INFO_STATE to INIT. A group opened by ADD_ADDITIONAL_GROUP determines where the property is written. No separate validation of duplicate tag names is performed here.

##### 3. Persistence and errors

The output remains in the JSON-building workspace until the surrounding history workflow extracts it. Unlike ADD_COLUMN_UPDATE, this method does not stage table/column assignments. It performs no direct DML or transaction control. The state-check error is explicit; its Oracle error number and propagation depend on R. The logging and JSON calls have no local exception handler.

**Source reference:** Body lines 1616–1629; Specification line 138.

**Signature**

```sql
procedure add_additional_info(p_tag_name varchar2, p_value varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tag_name` | IN | JSON property name in the current open object |
| `p_value` | IN | Text to serialize; NULL is explicitly emitted as JSON null |

**Dependencies:** RUHA3H.LOG, APEX_JSON.WRITE; [clear_addtional_data](#clear-addtional-data).

**Errors:** Invalid workspace state invokes R; JSON or logging errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="add-additional-info-2"></a>
#### add_additional_info

**Type:** Procedure

**Description**

Provides the DATE overload of [add_additional_info](#add-additional-info-1), using a consistent textual calendar-date representation for transaction metadata.

##### 1. Date conversion

The input is formatted with TO_CHAR(P_VALUE, 'dd.mm.yyyy') and passed with the original tag to the VARCHAR2 overload. For example, a date representing 9 December 2026 at 15:30 is written as the string 09.12.2026. The time-of-day component is not retained. A NULL date converts to NULL and the delegated JSON writer requests explicit null serialization.

##### 2. Inherited behavior

The delegated overload checks that the state is CLEAR or INIT, writes into the current JSON object and sets INIT on success. It logs the tag and formatted value. This wrapper has no independent initialization, validation, database DML or transaction control. The state-check error can propagate from the delegated call; the wrapper does not catch it.

**Source reference:** Body lines 1631–1635; Specification line 139.

**Signature**

```sql
procedure add_additional_info(p_tag_name varchar2, p_value date);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tag_name` | IN | JSON property name forwarded to the text overload |
| `p_value` | IN | Date serialized as dd.mm.yyyy; time component discarded |

**Dependencies:** [add_additional_info — VARCHAR2 overload](#add-additional-info-1).

**Errors:** Inherits the delegated overload's state and serialization errors. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="add-column-update-1"></a>
#### add_column_update

**Type:** Procedure

**Description**

Stages a change to a loan or tranche field using a configured tag-to-column mapping. It records old and proposed new values in package memory; it neither updates the target field nor checks the old value against the current database value.

##### 1. Workspace validation and mapping resolution

The procedure logs the tag, old/new values, tranche number and current state. CLEAR and INIT are the only accepted registration states. Any other state is reset to NULL and R is invoked.

The routine selects exactly one LOAN_HISTORY_MAPPING row matching TAG_NAME and HAS_TRANCHE_NO: N for a NULL tranche number and Y for a supplied tranche number. Any lookup exception, including no row or multiple rows, is converted to the tag-not-declared message. DATA_TYPE = 'UNKNOWN' is explicitly rejected. The remaining data types are not fully validated at this stage; finalization performs conversion.

##### 2. Collection indexing and tranche identification

Let M be MAX(FID) over LOAN_HISTORY_MAPPING. For a non-tranche change the working rank is zero. For a tranche change, the routine finds the document owning P_TRANCHE_NO in LOAN_TRANCHE_INFO and determines the tranche's ROW_NUMBER within that document ordered by TRANCHE_NO.

The collection index is rank × M + mapping FID. For example, with M = 100 and FID = 7, a non-tranche update occupies index 7, while the second tranche occupies index 207. These are illustrative values. The calculation depends on valid mapping FIDs and an unambiguous tranche lookup; the tranche SELECT has no dedicated exception handler.

##### 3. Stored record and replacement behavior

G_COLUMN_UPDATES at the calculated index stores TAG_NAME, TRANCHE_NO, TABLE_NAME, COLUMN_NAME, DATA_TYPE, OLD_VALUE and NEW_VALUE. The target table and column come from configuration, not directly from caller arguments. A subsequent registration at the same index replaces the entire previous record, including its old value; it is not an append-only history of every intermediate change. The state then becomes INIT.

##### 4. Deferred update and reversal

[finalize_addtional_process](#finalize-addtional-process) compares the staged values, serializes OLD/NEW and executes the generated updates. [reverse_update](#reverse-update) uses the same mapping path to stage restoration values. The collection stores old and new values in VARCHAR2(1000) fields, so oversized inputs can fail on assignment.

This method reads LOAN_HISTORY_MAPPING and, for tranche-specific changes, LOAN_TRANCHE_INFO. No direct target-table DML, COMMIT or ROLLBACK occurs. The caller is responsible for supplying a correct old value; it is not independently retrieved or verified here.

**Source reference:** Body lines 1637–1697; Specification lines 141–144.

**Signature**

```sql
procedure add_column_update(p_tag_name   varchar2,
                              p_old_value  varchar2,
                              p_new_value  varchar2,
                              p_tranche_no number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tag_name` | IN | Configured logical tag used to resolve target table, column and data type |
| `p_old_value` | IN | Caller-supplied previous value retained for history/reversal |
| `p_new_value` | IN | Proposed new text value converted at finalization |
| `p_tranche_no` | IN | Optional tranche number; determines mapping scope and collection rank |

**Dependencies:** RUHA3H.LOG, LOAN_HISTORY_MAPPING, LOAN_TRANCHE_INFO; [finalize_addtional_process](#finalize-addtional-process).

**Errors:** Invalid state, mapping lookup failure and UNKNOWN data type invoke R; tranche lookup and collection assignment errors can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="add-column-update-2"></a>
#### add_column_update

**Type:** Procedure

**Description**

Stages a mapped DATE field change by converting both dates to strings and delegating to the VARCHAR2 registration overload.

##### 1. Formatting and registration

The old and new values are converted separately with TO_CHAR(value, 'dd.mm.yyyy'). The tag and tranche number are forwarded unchanged by name to [add_column_update](#add-column-update-1). NULL dates remain NULL. For example, 9 December 2026 14:00 and 10 December 2026 09:00 become 09.12.2026 and 10.12.2026.

##### 2. Precision and mapping implications

Time-of-day is discarded. Dates differing only in time can therefore become equal strings and be skipped during normal finalization. The wrapper does not force the configured mapping DATA_TYPE to DATE; the mapping controls how the value is later rendered into SQL. Correct DATE mappings are necessary for the expected TO_DATE conversion during finalization.

##### 3. Effects and errors

The delegated overload checks workspace state, resolves the mapping and stages the values in G_COLUMN_UPDATES. This wrapper contains no direct DML or transaction control and does not intercept mapping or state errors.

**Source reference:** Body lines 1699–1708; Specification lines 145–148.

**Signature**

```sql
procedure add_column_update(p_tag_name   varchar2,
                              p_old_value  date,
                              p_new_value  date,
                              p_tranche_no number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tag_name` | IN | Configured logical tag passed to the text registration overload |
| `p_old_value` | IN | Previous date formatted as dd.mm.yyyy |
| `p_new_value` | IN | New date formatted as dd.mm.yyyy |
| `p_tranche_no` | IN | Optional tranche number forwarded unchanged |

**Dependencies:** [add_column_update — VARCHAR2 overload](#add-column-update-1).

**Errors:** Inherits mapping and state errors from the delegated overload. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="finalize-addtional-process"></a>
#### finalize_addtional_process

**Type:** Procedure

**Description**

Applies staged mapped-column changes and writes audit metadata into the active JSON output. This is the point at which staged changes become actual database UPDATE statements. It does not itself insert LOAN_OPERATION_HISTORY or commit.

##### 1. Entry state and change eligibility

The routine requires G_ADDITIONAL_INFO_STATE to be CLEAR, INIT or REVERSE; otherwise it invokes R. It iterates through G_COLUMN_UPDATES in associative-array order. During ordinary processing, an entry qualifies when NVL(old_value,'null') differs from NVL(new_value,'null'). In REVERSE state every staged entry qualifies. The string sentinel means a NULL value and the literal text null compare as equal in normal mode.

##### 2. Loan-level OLD and NEW metadata

The procedure opens an OLD JSON object and writes qualifying non-tranche old values using explicit-null serialization. It then opens NEW, writes their new values, and builds one UPDATE statement per mapped target table in G_UPDATE_QUERYS. Each additional column mapped to the same table is appended to its SET clause. Tranche numbers are collected separately without duplicates.

##### 3. SQL value conversion

The private DATA_TYPED_VALUE helper renders NULL as the unquoted SQL literal null. NUMBER uses FMT_NUM (TO_CHAR, leading-zero handling for magnitudes below one, comma-to-dot replacement); DATE uses TO_DATE with dd.mm.yyyy; VARCHAR2 and CHAR are wrapped in single quotes. Other types invoke R. These are constructed SQL expressions, not bound parameters. Number conversion depends on valid numeric input and session settings. The string path does not escape embedded apostrophes; mapping integrity and value handling require review before use with unrestricted input.

##### 4. Allowed targets and row selection

| Scope | Permitted target | WHERE predicate |
|---|---|---|
| Loan | KRD_TEKLIF_DETAY, KRD_TESIS, KRD_ODEME_PLAN | SENED_NO = P_DOC_NO |
| Offer | KRD_TEKLIF | TEKLIF_ID = P_OFFER_ID |
| Tranche | LOAN_TRANCHE_INFO | DOC_NO = P_DOC_NO and TRANCHE_NO = current tranche |

Other mapped table names trigger R. Target column names are taken directly from mapping metadata. Statements are executed via EXECUTE IMMEDIATE. On execution failure, the generated statement is passed to P and R is invoked with the target table name. Neither affected-row count nor the current database value is checked against the recorded old value. The predicates alone determine which rows are updated.

##### 5. Tranche-specific changes

If qualifying tranche changes exist, a TRANCHES JSON object is opened. Each tranche number becomes a nested object key with its own OLD and NEW properties. G_UPDATE_QUERYS is reset for each tranche, then rebuilt from that tranche's changes and executed using the tranche-specific predicate. Loan-level updates have already been executed before the tranche loop.

##### 6. Snapshot references and final state

The routine appends a LOGGING array containing the table names in G_TABLE_LOGS (registered by TABLE_LOG_OPERATION). It sets the package state to FINISH. It does not close the root JSON object or read/free the CLOB output. CREATE_LOAN_HISTORY handles those steps when inserting/updating an I/U history operation.

Illustrative metadata fragment for a mapped loan field and one tranche:

```json
{
  "OLD": {"FIELD_A": "10"},
  "NEW": {"FIELD_A": "15"},
  "TRANCHES": {"123": {"OLD": {"FIELD_B": "2"}, "NEW": {"FIELD_B": "3"}}},
  "LOGGING": ["LOAN_PAYMENT_PLAN"]
}
```

The tags and values in this example are hypothetical; the actual mapping configuration defines the permitted tags.

##### 7. Transaction boundary and operational caveats

No explicit COMMIT or ROLLBACK appears in this routine. If a later statement fails after earlier statements have succeeded, the routine does not itself undo the preceding changes; the surrounding transaction and R implementation determine the outcome. It also does not clear the staged collections after FINISH; the next initialization resets them. Do not equate FINISH with a committed transaction.

**Source reference:** Body lines 1726–1996; Specification lines 153–154.

**Signature**

```sql
procedure finalize_addtional_process(p_doc_no   varchar2,
                                       p_offer_id varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document identifier used in loan and tranche UPDATE predicates |
| `p_offer_id` | IN | Offer identifier used in the KRD_TEKLIF UPDATE predicate |

**Dependencies:** APEX_JSON, RUHA3H.LOG, LOAN_TRANCHE_API.G_LOAN_TRANCHE_TAB, dynamic SQL; [add_column_update](#add-column-update-1), [create_loan_history](#create-loan-history).

**Errors:** Invalid state, unsupported data type/table and failed UPDATE invoke R. No local rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="reverse-update"></a>
#### reverse_update

**Type:** Procedure

**Description**

Restores mapped loan and tranche fields from the OLD values recorded in a historical loan operation, restores logged table snapshots and requests deletion of related caller-linked operations. It reuses the current mapping and finalization machinery rather than replaying the original SQL.

##### 1. Load original operation and loan identity

The routine selects DOC_NO, ADDITIONAL_INFO and TRN_DATE from LOAN_OPERATION_HISTORY by TX_FID. Any lookup failure invokes R. It then obtains TEKLIF_ID from KRD_TEKLIF_DETAY by document number; any failure sets the offer identifier to the literal X instead of raising an error at that point. This fallback can affect offer-level restoration.

##### 2. Related operation deletion

Before initializing the restoration workspace, the routine finds history rows with the same document and original transaction date whose ADDITIONAL_INFO.CALLER_TX_FID equals P_TX_FID. It invokes DO_DELETE_OPERATION for each related transaction, using that procedure's default controls. The cursor specifies no ORDER BY or explicit cycle protection. The behavior and transaction effects of child deletion depend on that procedure.

##### 3. Restore logged tables

After CLEAR_ADDTIONAL_DATA, parse the original JSON and extract NEW, OLD and LOGGING. For each entry in the LOGGING array (zero-based JSON indexes), call TABLE_LOG_OPERATION with RESTORING, passing the original document, table name and transaction ID. This restores table snapshots according to the delegated routine's table-specific implementation.

##### 4. Register previous values

For every key present in the root NEW object, the procedure registers a mapped update with old input NULL and new input equal to the original OLD object's string value for that key. For each nested TRANCHES object entry, it repeats the process with the tranche number converted from the object key. The old values are retrieved from history; current mapping configuration is used to resolve target fields.

For example, an original change from 10 to 15 is reversed by staging NULL as the old input and 10 as the new value. This is not a comparison against the current database value 15. A later unrelated update is not detected by this procedure itself.

##### 5. Finalization and transaction effects

Set G_ADDITIONAL_INFO_STATE to REVERSE, then call FINALIZE_ADDTIONAL_PROCESS with the original document and resolved offer identifier. REVERSE mode forces processing of staged entries even if their old and new values compare equal. The method does not itself delete the original history record, reverse all possible journal entries, or explicitly commit/rollback; related effects come from the delegated routines and caller.

JSON structure, current mapping availability, retained snapshot rows and related-operation deletion are prerequisites for reliable restoration. There is no local catch-all for JSON parsing or finalization errors.

**Source reference:** Body lines 1998–2107; Specification line 156.

**Signature**

```sql
procedure reverse_update(p_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Original transaction whose history metadata and snapshots drive restoration |

**Dependencies:** JSON_OBJECT_T, JSON_ARRAY_T, [do_delete_operation](#do-delete-operation), [table_log_operation](#table-log-operation), [add_column_update](#add-column-update-1), [finalize_addtional_process](#finalize-addtional-process).

**Errors:** History lookup failure invokes R; offer lookup falls back to X. JSON, mapping, restore and child-operation errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="create-loan-history"></a>
#### create_loan_history

**Type:** Procedure

**Description**

Records a loan operation and its monetary movements from posted journals, serializes operation metadata, and coordinates the lifecycle of interest-calculation residuals. It supports history modes I, U and D, with distinct insertion and deletion paths.

##### 1. Resolve transaction and operation context

Unless P_TRN_TYPE = 'C' (or the comparison evaluates NULL), retrieve the operation definition from LOAN_OPERATION_DESC by exact OPER_TYPE. Missing or ambiguous configuration invokes R. When P_TX_FID is NULL, allocate a local transaction FID through TRN_BROKER.GET_ID and register it as EOD with the configured caller, procedure label System Fis and branch 801. P_TX_FID is IN, so a generated local identifier is not returned through it.

Validate one GLBL_TRANSACTION record with FID equal to the local FID, TRN_DATE = P_TRN_DATE, TRN_ARG = P_TRN_TYPE and TRN_CALLER = NVL(configured caller, row caller). No explicit TRN_STATE filter is applied. The C code bypasses this initial lookup but is not supported by the later history-mode dispatch.

##### 2. I and U: finalize and serialize metadata

For modes I and U, require NVL(G_ADDITIONAL_INFO_STATE,'FINISH') = 'FINISH'. Otherwise set the state to NULL and invoke R with the incomplete-operation message. This enforces prior FINALIZE_ADDTIONAL_PROCESS when the mapped-update or metadata workspace is in use.

If the state is NULL, initialize a fresh JSON workspace via CLEAR_ADDTIONAL_DATA. If P_ADD_INFO is non-NULL, set the state to INIT and append its TAG_NAME/TAG_VALUE pairs using the VARCHAR2 ADD_ADDITIONAL_INFO overload. Close the root JSON object, obtain the CLOB output, free that output and call CLEAR_ADDTIONAL_DATA(NULL). This sequence resets package collections before history insertion.

##### 3. Derive monetary movements from journals

Select posted GL_JOURNAL_LINES rows (JE_STATUS = P) for the local transaction FID. Join to CS_ACCOUNT using TO_NUMBER(journal CUSTOMER_NO) = ACCOUNT_NO and journal ACCOUNT_NO = ACCOUNT_SUB. Require a non-NULL loan document and exclude ACC_TYPE = PYMT. The join has no explicit branch predicate, and the primary insert does not filter by P_DOC_NO.

Compute the signed movement of each journal line using GET_GL_ACC_ACTIVE_PASSIVE on the account's BANK_ACCOUNT:

| Classification | Signed movement |
|---|---|
| A | NVL(ENTERED_DR,0) - NVL(ENTERED_CR,0) |
| Any other classification, including NULL | NVL(ENTERED_CR,0) - NVL(ENTERED_DR,0) |

These are transaction movements, not end-of-day account balances. For example, an active principal account with a debit of 500 and credit of 100 contributes +400, while a passive account with the same amounts contributes -400.

Pivot SUM(amount) by loan document and account type. The 37 explicit movement categories are MAIN, INT, MAIN_TOP, INT_TOP, OVD_MAIN, OVD_INT, OVD_INT_TOP, OVD_CALC_INT, PEN_MAIN, PEN_INT, LIM, NPL_MAIN, NPL_INT, NPL_OVD_MAIN, NPL_OVD_INT, NPL_OVD_CALC_INT, NPL_PEN_MAIN, NPL_PEN_INT, NPL_MAIN_TOP, NPL_INT_TOP, NPL_OVD_INT_TOP, LP_MAIN, FROZEN_INT, FROZEN_PEN_INT, NPL_FROZEN_INT, NPL_FROZEN_PEN_INT, NON_CUST_PYMT, MAIN_TRS, INT_TRS, TRS_CALC_INT, NPL_MAIN_TRS, NPL_INT_TRS, NPL_TRS_CALC_INT, INT_VIRT, NPL_LP_MAIN, NPL_LP_PART_MAIN and NPL_LP_PART_PYMT.

The pivot inserts corresponding amount columns with the operation type, transaction date/FID, history mode and JSON. Unmatched pivot categories can remain NULL. This path can insert history for more than one loan document if the journal selection contains multiple documents. The FID column is explicitly supplied as NULL; identifier assignment depends on the target schema.

##### 4. Metadata-only fallback and U semantics

If the journal-based INSERT affects zero rows and the resolved operation type is non-NULL, insert a minimal history record using P_DOC_NO and the same transaction metadata. This permits a history record even when there are no qualifying posted monetary movements.

Despite the mode label U, this method performs INSERT for both I and U. It does not execute an UPDATE of an existing history row for U. The separate [update_loan_history](#update-loan-history) procedure performs monetary refresh through MERGE.

##### 5. D: mark history as deleted and enforce sequence control

UPDATE LOAN_OPERATION_HISTORY.TRN_TYPE to D for the local FID and DOC_NO = NVL(P_DOC_NO,DOC_NO), returning the document into a local variable. There is no physical DELETE of the history row and no explicit row-count check. The scalar returned document is used for the next control; callers should ensure the intended history identity is unambiguous.

When operation configuration DELETE_CONTROL = Y, query later history FIDs for that returned document, the same transaction date and TRN_TYPE different from D. A later FID is defined by TX_FID greater than the current FID, not a timestamp. If any exist, invoke R with a list of operations that must be deleted first.

The status update precedes this check. Therefore a rejected deletion needs appropriate surrounding transaction handling; the procedure does not roll it back itself.

Example: for document L1 and one business date, if transaction 101 is being deleted while 102 remains nondeleted, DELETE_CONTROL = Y reports 102 as a prerequisite deletion.

##### 6. Residual lifecycle following history changes

After the mode-specific operation, iterate history rows for the local FID and optional document. When a row's TRN_TYPE is I, call LOAN_INT_DIFF_OPERATION in CLOSE mode for the following nonzero principal movement categories. When it is D, use OPEN mode with the same mappings. No residual action is defined for U.

| Nonzero history amount | Source account | Accrual account(s) |
|---|---|---|
| MAIN_AMOUNT | MAIN | INT |
| NPL_MAIN_AMOUNT | NPL_MAIN | NPL_INT |
| MAIN_TRS_AMOUNT | MAIN_TRS | TRS_CALC_INT |
| NPL_MAIN_TRS_AMOUNT | NPL_MAIN_TRS | NPL_TRS_CALC_INT |
| OVD_MAIN_AMOUNT | OVD_MAIN | OVD_CALC_INT, PEN_MAIN |
| NPL_OVD_MAIN_AMOUNT | NPL_OVD_MAIN | NPL_OVD_CALC_INT, NPL_PEN_MAIN |

Each call receives the history operation, document and FID, P_TRN_DATE, EOD/SOD marker D, NULL payment date and zero plan/current interest amounts. Original amount is zero for CLOSE and NULL for OPEN. The output is stored in a temporary variable and not subsequently used.

As described in [loan_int_diff_operation](#loan-int-diff-operation), CLOSE marks open residuals for the specified document and account combination with the transaction FID, whereas OPEN reopens rows by CLOSE_TX_FID. The OPEN delegate's predicate is not further restricted by the account arguments; repeated OPEN calls for one FID should be understood in light of that actual predicate.

##### 7. Transaction handling and error boundaries

Any mode outside I, U and D reaches the final R validation. The outer WHEN OTHERS calls CLEAR_ADDTIONAL_DATA(NULL), then R(SQLERRM). It does not execute a rollback. The procedure inserts or updates history and can update residual history through delegated calls, but contains no explicit COMMIT or ROLLBACK. History, journal posting, metadata updates and residual changes must be coordinated by the surrounding operation.

**Source reference:** supplied LOAN_API Body, lines 5433–5930; Specification, lines 375–380.

**Signature**

```sql
procedure create_loan_history(p_oper_type VARCHAR2 default null,
                                p_doc_no    VARCHAR2 default null,
                                p_trn_date  DATE default glbl.getsysdate,
                                p_tx_fid    NUMBER,
                                p_trn_type  varchar2,
                                p_add_info  add_info_tab default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Exact operation code used to resolve LOAN_OPERATION_DESC |
| `p_doc_no` | IN | Optional document for fallback insertion, deletion and residual processing; not a primary journal-selection filter |
| `p_trn_date` | IN | Transaction date required to match GLBL_TRANSACTION and used in history and deletion control |
| `p_tx_fid` | IN | Existing transaction FID; NULL can allocate a local FID that is not returned |
| `p_trn_type` | IN | I or U inserts history; D marks existing history as deleted |
| `p_add_info` | IN | Optional collection of additional text tag/value pairs for I/U JSON metadata |

**Dependencies:** TRN_BROKER, GLBL_TRANSACTION, LOAN_OPERATION_DESC, LOAN_OPERATION_HISTORY, GL_JOURNAL_LINES, CS_ACCOUNT, APEX_JSON; [get_gl_acc_active_passive](#get-gl-acc-active-passive), [finalize_addtional_process](#finalize-addtional-process), [loan_int_diff_operation](#loan-int-diff-operation). See [Dependency register](dependencies.md).

**Errors:** Operation/transaction lookup failure, incomplete metadata state, invalid history mode and deletion-order violations invoke R; outer handler clears metadata workspace and reports SQLERRM. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="update-loan-history"></a>
#### update_loan_history

**Type:** Procedure

**Description**

Refreshes the monetary movement fields of an existing loan-history operation using the currently posted accounting lines. It also applies operation-specific plan control and can invoke tranche overdue-amount correction.

##### 1. Required transaction and unique history record

Reject NULL P_TX_FID through R. Select exactly one LOAN_OPERATION_HISTORY record for the FID, without a document, transaction-mode or date filter. NO_DATA_FOUND, TOO_MANY_ROWS and other lookup failures are reported through separate R messages. Unlike CREATE_LOAN_HISTORY, no missing-history insert or new transaction allocation is attempted.

##### 2. Reconstruct accounting movements

Select GL_JOURNAL_LINES with JE_STATUS = P and the supplied transaction FID. Join CS_ACCOUNT using TO_NUMBER(CUSTOMER_NO) = ACCOUNT_NO and journal ACCOUNT_NO = ACCOUNT_SUB. Require a non-NULL loan document and exclude PYMT and CURRENT account types.

For GL accounts classified A, calculate debit minus credit; otherwise calculate credit minus debit, with each entered amount normalized through NVL(...,0). The formula matches CREATE_LOAN_HISTORY. Pivot the movement sums by loan document and the 37 account types used by CREATE_LOAN_HISTORY plus FEE.

##### 3. Refresh via MERGE

MERGE into LOAN_OPERATION_HISTORY using the pivot result and ON (history.TX_FID = source.TX_FID). The statement has WHEN MATCHED THEN UPDATE only. It refreshes the movement columns, including FEE_AMOUNT, rather than accumulating differences onto existing values. A NULL pivot value is assigned directly to the corresponding amount field. The operation type, history mode, additional JSON, original document and transaction date are not overwritten.

The merge key does not include the source loan document. Because the source groups by document, multiple source documents for one transaction may lead to multiple source rows matching the same target. Such cardinality is not resolved by an explicit aggregation across documents or a tie-breaking rule. An empty source produces no monetary update, but subsequent operation controls still execute.

Example: if an existing history row records MAIN_AMOUNT = 100 and the refreshed active-account debit-minus-credit total is 80, the merge sets MAIN_AMOUNT to 80, not 180. If no qualifying posted line exists, this example's existing 100 is not explicitly reset by an empty merge source.

##### 4. Apply configured controls

Load LOAN_OPERATION_DESC by the original history row's OPER_TYPE. Any lookup failure invokes R with the operation and SQLERRM.

| Condition | Follow-up |
|---|---|
| PLAN_CONTROL = Y | DO_PLAN_CONTROL(original DOC_NO), using its default logical date |
| OPER_TYPE in PAYMENT, CLOSE, TRANCHE, WOFF_PAYMENT | LOAN_TRANCHE_API.OVD_AMOUNT_CORRECTION with original TRN_DATE, DOC_NO and TX_FID as caller FID |

The plan control precedes overdue correction, and the two conditions are independent. A failure that propagates from plan control prevents reaching correction. This wrapper does not verify whether the original loan uses tranches before invoking the correction method; eligibility and the detailed effects belong to that external implementation.

##### 5. Comparison and transaction boundary

| Aspect | CREATE_LOAN_HISTORY | UPDATE_LOAN_HISTORY |
|---|---|---|
| Main action | INSERT for I/U; mark D | Matched monetary UPDATE |
| Journal exclusion | PYMT | PYMT, CURRENT |
| FEE pivot/amount | Not present | Present |
| Metadata JSON | Serialized for I/U | Preserved |
| Residual OPEN/CLOSE | Explicitly invoked for I/D | No direct invocation |

The routine performs a MERGE and delegates further validation/correction; there is no explicit COMMIT, ROLLBACK or outer exception handler. A downstream error may occur after the monetary update, so the caller's transaction handling is important.

**Source reference:** supplied LOAN_API Body, lines 5932–6084; Specification, line 382.

**Signature**

```sql
procedure update_loan_history(p_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Required transaction FID; must identify exactly one existing history record |

**Dependencies:** LOAN_OPERATION_HISTORY, GL_JOURNAL_LINES, CS_ACCOUNT, LOAN_OPERATION_DESC, LOAN_TRANCHE_API.OVD_AMOUNT_CORRECTION; [get_gl_acc_active_passive](#get-gl-acc-active-passive), [do_plan_control](#do-plan-control), [create_loan_history](#create-loan-history). See [Dependency register](dependencies.md).

**Errors:** NULL FID, missing/duplicate history and operation-definition lookup failures invoke R; MERGE or dependent control failures can propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

### Functions

<a id="get-additional-info"></a>
#### get_additional_info

**Type:** Function

**Description**

Retrieves one root-level metadata property from the JSON associated with a recorded loan transaction.

##### 1. History lookup

SELECT * INTO a LOAN_OPERATION_HISTORY row matches TX_FID to P_TX_FID. The query has no additional filter on loan, date or transaction type; it requires exactly one row. It does not select an arbitrary latest row if multiple records match.

##### 2. JSON extraction

JSON_OBJECT_T.PARSE converts ADDITIONAL_INFO into an object. GET_STRING(P_TAG_NAME) reads the requested property directly from that object. For example, a stored document containing {"CALLER_TX_FID":"12345","OLD":{"STATUS":"NORM"}} can be queried for CALLER_TX_FID to obtain 12345 as text. The method does not traverse dotted paths or nested OLD/NEW/TRANCHES objects explicitly.

Missing or incompatible keys follow the Oracle JSON getter's behavior; the function supplies no custom fallback or error handling. Missing history, duplicate history, malformed JSON and conversion errors are likewise not intercepted locally.

##### 3. Data and transaction effects

Reads LOAN_OPERATION_HISTORY only. No DML, COMMIT or ROLLBACK. The returned value is the string extracted by the Oracle JSON getter, not a reconstructed business record.

**Source reference:** Body lines 1710–1724; Specification lines 150–151.

**Signature**

```sql
function get_additional_info(p_Tx_fid number, p_tag_name varchar2)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Tx_fid` | IN | Transaction identifier; history lookup must match one row |
| `p_tag_name` | IN | Root JSON property name passed to GET_STRING |

**Returns:** VARCHAR2 value from JSON_OBJECT_T.GET_STRING(P_TAG_NAME).

**Dependencies:** LOAN_OPERATION_HISTORY, JSON_OBJECT_T.

**Errors:** No local exception handler; lookup and JSON processing failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

<a id="is-online-offer"></a>
#### is_online_offer

**Type:** Function

**Description**

Classifies a memorandum as online by testing its identifier and recursively tracing its linked application identifiers.

##### 1. Direct classification

If P_MEMORANDUM_ID LIKE 'LO%', immediately return Y without querying the database. This checks the identifier prefix; it does not verify that a matching memorandum exists.

##### 2. Follow the application chain

Otherwise iterate KRD_SCOR_MAIN rows whose ERIZE_KOD equals the input. For the first row encountered, return N if ERIZE_APP is NULL; otherwise recursively invoke IS_ONLINE_OFFER with ERIZE_APP and return its result. If no row matches, return N. The cursor has no ORDER BY and the return inside the loop means it does not inspect later matching rows.

For example, a memorandum A linked to B, which is linked to LO123, returns Y. A chain ending at a row without an application link returns N. These are hypothetical identifiers.

##### 3. Constraints and effects

No cycle detection or recursion-depth guard exists. Cyclic application links can recurse until a runtime resource limit is reached. NULL input normally yields N because neither the prefix test nor the equality query selects a match. There is no local exception handler, direct DML, commit or rollback.

**Source reference:** Body lines 4423–4440; Specification line 312.

**Signature**

```sql
function is_online_offer(p_memorandum_id varchar2) return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_memorandum_id` | IN | Memorandum/application identifier; direct LO prefix or recursively linked ERIZE_APP |

**Returns:** VARCHAR2 Y for an LO-prefix identifier reached directly or recursively; otherwise N.

**Dependencies:** KRD_SCOR_MAIN; recursive IS_ONLINE_OFFER call. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; recursive or query errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Domain](#domain-history-metadata-and-reversal)

---

