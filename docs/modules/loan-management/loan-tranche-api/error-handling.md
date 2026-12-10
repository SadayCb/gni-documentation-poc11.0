# LOAN_TRANCHE_API — Error Handling & Transaction Boundaries

[← Back to Overview](README.md)

All 27 public declarations are synchronized with the API Reference error summaries. The exact external R contract and Oracle runtime behavior are not established by the supplied source. The tranche error codes are not interchangeable with the standard LOAN_API codes.

## Plan diagnostic catalog

| Code | Active meaning |
|---|---|
| E-001 | Contract lookup failure, invokes R |
| E-002 | Base schedule lookup failure, invokes R |
| E-003 | Schedule type missing; collect diagnostic and default both flags to Y |
| E-005 | Remaining-principal inconsistency; inactive constant guard |
| E-006 | Nonzero payable account balance on incorrect status type |
| E-007 | Outstanding plan versus tranche balance mismatch; INT only when plan exceeds balance |
| E-008 | Open interest row without matching principal row |
| E-010 | Due unpaid interest exceeds calculated accumulator |
| E-011 | Projected future interest difference beyond tolerance |
| E-012 | Tranche master versus summed operation history mismatch |
| E-013 | Accounting balance versus tranche total mismatch |
| E-013 | Positive scheduled interest on grace row (separate check) |
| E-014 | Positive unallocated interest remains on exact ON_DUE_DAY date |
| E-019 | Future interest row is closed |

GET_PLAN_ERROR counts every diagnostic but appends at most nine detail messages; SHORT does not activate its disabled short-message guard. The outer handler returns SQLERRM. DO_PLAN_CONTROL receives the text in a 4000-character-declared buffer and calls R on non-NULL. It does not itself perform the standard LOAN_API exemption lookup. See [get_plan_error](api-reference.md#get-plan-error) and [do_plan_control](api-reference.md#do-plan-control).

## Public method error register

| Public declaration | Error or limitation |
|---|---|
| [do_create_tranche](api-reference.md#do-create-tranche) | Mandatory CREATE input, contract lookup, disabled tranche flag, deletion transaction lookup or invalid mode invokes R; outer handler adds procedure context. |
| [create_tranche](api-reference.md#create-tranche) | Contract/schedule/parameter lookup failures, duplicate main tranche or incompatible manual-term argument invoke application errors; other DML and delegated failures propagate. |
| [do_merge_tranche](api-reference.md#do-merge-tranche) | Missing schedule header, ambiguous destination or invalid snapshot identity invokes R; other query, DML and delegated errors propagate. |
| [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) | Unsupported non-NULL schedule creation rule or dependent failure reaches R; per-tranche handler adds context; no explicit rollback. |
| [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) | Missing/duplicate conversion mapping or target schedule invokes R; inner tranche handler adds context; MERGE, generator and other errors may propagate. |
| [get_plan_payment_amount](api-reference.md#get-plan-payment-amount) | No explicit business error; SQL failures propagate. |
| [get_Annuity_Amount](api-reference.md#get-annuity-amount) | No explicit business error; query errors propagate. |
| [distribute_payments_between_tranches](api-reference.md#distribute-payments-between-tranches) | No explicit remainder/amount validation or local exception handler; mapping, SQL and collection-access errors propagate. |
| [generate_allocated_payment_list](api-reference.md#generate-allocated-payment-list) | No explicit wrapper validation of total or tranche selector; allocation, query and collection errors propagate. |
| [do_tranche_operation](api-reference.md#do-tranche-operation) | Negative typed input allocation, undeclared account mapping or invalid process invokes R; private/delegated failures propagate; outer handler clears allocation globals and re-raises. |
| [do_int_calculation](api-reference.md#do-int-calculation) | Invalid loan configuration, excessive uncalculated days, ambiguous stop lookup, negative result under the negative branch or missing selected counter invokes R. Per-loan exception triggers rollback and batch error logging. |
| [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range) | Multiple eligible main tranches, WOFF status or negative charge invokes R; per-loan handler adds document context. |
| [get_pen_info_for_calc](api-reference.md#get-pen-info-for-calc) | Negative aggregate exposure or overdue age invokes R; SQL errors propagate. |
| [get_ovd_trs_oper_type](api-reference.md#get-ovd-trs-oper-type) | Negative current or overdue balance invokes R; delegated date-calculation errors may propagate. |
| [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) | Missing product or delegated failure is handled within the group by rollback and batch logging; queue preparation/final utility failures are outside that handler. |
| [ovd_amount_correction](api-reference.md#ovd-amount-correction) | Missing/duplicate conversion configuration, multiple selected main tranches or an unallocated overdue-principal remainder invokes R; delegated errors propagate. |
| [get_loan_info](api-reference.md#get-loan-info) | Lookup failures invoke RAISE_APPLICATION_ERROR(-20007) with configured GNI_SYSTEM_KREDIT_TABLE_SEHV message. |
| [calculate_date](api-reference.md#calculate-date) | Invalid non-NULL mode, configured rule lookup or dynamic execution failure invokes R; invalid dates or day values can fail or prolong loops. |
| [get_ovd_date](api-reference.md#get-ovd-date) | Scalar contract/product lookup and delegated date-rule failures propagate; no local exception handler. |
| [get_Pym_Startdate](api-reference.md#get-pym-startdate) | Missing fallback start or final date earlier than logical date invokes R. Date reconstruction errors use month-end fallback; other failures propagate. |
| [create_tranche_history](api-reference.md#create-tranche-history) | No matching tranche UPDATE or unsupported mode invokes R; direct DML and residual delegate errors propagate. |
| [table_log_operation](api-reference.md#table-log-operation) | NULL required identity or unsupported mode for a recognized table invokes R; SQL errors propagate; absent snapshots are not explicitly rejected. |
| [delete_tranche](api-reference.md#delete-tranche) | No explicit business validation; DML and constraint failures propagate. |
| [do_delete_operation](api-reference.md#do-delete-operation) | No explicit local validation or handler; restore, history and deletion failures propagate. |
| [apex_krd2204_2_view](api-reference.md#apex-krd2204-2-view) | No explicit local business error; invalid collection indexes or delegated account-type mapping failures may propagate. |
| [get_plan_error](api-reference.md#get-plan-error) | Returns collected diagnostics or SQLERRM from the outer handler; declaration-time failures can escape. E-001/E-002 invoke R within the executable block. |
| [do_plan_control](api-reference.md#do-plan-control) | Non-NULL returned diagnostic invokes R; oversized diagnostic or propagated exceptions can fail before that call. |

## Transaction behavior

| Method / path | Explicit transaction behavior |
|---|---|
| [do_payment_plan_creation](api-reference.md#do-payment-plan-creation) | Per-tranche COMMIT; exception invokes R without explicit rollback |
| [do_overdue_transit_operation](api-reference.md#do-overdue-transit-operation) | Queue preparation COMMIT; group COMMIT or ROLLBACK and batch error logging |
| [do_int_calculation](api-reference.md#do-int-calculation) | Per-loan COMMIT or ROLLBACK and batch error logging |
| [do_int_calculation_by_range](api-reference.md#do-int-calculation-by-range), [ovd_amount_correction](api-reference.md#ovd-amount-correction) | No explicit wrapper commit/rollback; delegated accounting |
| [create_tranche](api-reference.md#create-tranche), [do_merge_tranche](api-reference.md#do-merge-tranche), [do_payment_plan_conversion](api-reference.md#do-payment-plan-conversion) | No explicit wrapper commit/rollback; delegated schedule logging may commit autonomously |
| [do_tranche_operation](api-reference.md#do-tranche-operation) | Global cleanup and re-raise on failure; no explicit commit/rollback |
| [table_log_operation](api-reference.md#table-log-operation), [do_delete_operation](api-reference.md#do-delete-operation), [delete_tranche](api-reference.md#delete-tranche) | Destructive restore/delete DML; no explicit commit/rollback |
| [LOAN_API.create_schedule](../loan-api/api-reference.md#create-schedule) | Delegated autonomous request/error log commits independent of caller |

Do not assume that R or a caller ROLLBACK reverses autonomous logs or prior committed candidates. Verify transaction ownership in the calling services and use isolated test fixtures.

## Review observations and test priorities

The current source documents a repeated local declaration in DO_CREATE_TRANCHE; compilation was not verified. The distribution wrapper does not assert a full allocation, and P_TRANCHE_NO is unused in its active implementation. Snapshot restore does not independently reject absent logged rows, and the restored plan column list omits FID and IS_GRACE_PAYMENT. The reversal wrapper can restore master snapshots before negating INT_CALCULATION history. These are source observations, not confirmed production defects. Validate exact data, configuration and caller behavior before changing PL/SQL.

[← Back to Overview](README.md)
