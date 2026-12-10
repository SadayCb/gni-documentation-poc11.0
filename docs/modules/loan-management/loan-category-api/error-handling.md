# LOAN_CATEGORY_API — Error Handling & Transaction Boundaries

[← Back to Overview](README.md)

This register covers all 14 public declarations and the observed diagnostics, not a complete Oracle exception catalog. R/P and delegated services have external contracts.

## Court decision diagnostics

| Trigger | Active effect |
|---|---|
| Declared component total mismatch | Upload status message; adjacent raise commented out |
| Counter account lookup fails | ERR; no explicit return |
| ED history query fails other than NO_DATA_FOUND | Upload status message; no explicit reset/raise |
| Standard ED current exposure not strictly above adjusted debt | Upload status message |
| DD previous ED lookup NO_DATA_FOUND | Swallowed; no explicit FID reset |
| Other previous ED lookup failure | ERR; commented-out raise |
| Reserve/expense ACCOUNT_ID lookup fails | Upload diagnostic; adjacent raise commented out |
| Open contract reaches end of category block | OK can overwrite earlier diagnostics |
| Closed contract | Closed-loan message; common finalization still reachable |
| No posted rows after conditional POST | No explicit termination; common stop/plan/history remains reachable |
| Other per-decision exception | Store SQLERRM and raise -20001; no explicit rollback or continue |

See [apply_court_decision](api-reference.md#apply-court-decision), sections 1–40. PROCESS_STATUS Y is reached after successful normal continuation, not an independent assertion of accounting completeness.

## Public method error register

| Method | Observed error or limitation |
|---|---|
| [run_loan_category](api-reference.md#run-loan-category) | No explicit local validation or exception handler; buffer, parse and called-routine errors propagate. |
| [set_new_category](api-reference.md#set-new-category) | No explicit business validation; schema/DML/user resolution errors may propagate. The NO_DATA_FOUND handler around UPDATE does not turn zero-row updates into an error. |
| [set_charge_off_status](api-reference.md#set-charge-off-status) | Dynamic INSERT handler invokes R with rule-code context; parse, conversion, DML and other errors may propagate; no outer rollback handler. |
| [apply_court_decision](api-reference.md#apply-court-decision) | Several validation/lookup handlers update upload-log status without raising; the open-loan OK update can overwrite these messages. Other per-decision failures are re-raised as -20001 with SQLERRM; no explicit local rollback or continuation. Missing posted journal rows are not an explicit error gate for later finalization. |
| [inst_accounting_data](api-reference.md#inst-accounting-data) | No local business validation or exception handler; DML and commit failures propagate. Document population and target schema behavior are not established. |
| [fill_acc_tab](api-reference.md#fill-acc-tab) | Missing or duplicate loan lookup rows raise NO_DATA_FOUND or TOO_MANY_ROWS; other SQL/collection errors propagate. Empty selection returns an empty collection. |
| [do_close_operation](api-reference.md#do-close-operation) | Invalid mode raises -20001. Account/contract closure mismatch, configured insertion errors and candidate failures invoke R; no explicit local rollback. |
| [do_close_loans_ex](api-reference.md#do-close-loans-ex) | Dynamic preparation failures propagate; limit and candidate errors invoke R; no explicit local rollback. |
| [collect_payment](api-reference.md#collect-payment) | Tracking-sum query errors invoke R with current-account context; posting failures raise -20001 with customer context. Other errors propagate; no outer rollback handler. |
| [is_payed](api-reference.md#is-payed) | No local validation or handler; delegated failures propagate. |
| [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) | Caught query errors are replaced by application error -20001 identifying the contract. Empty aggregates return NULL, not an error. |
| [has_payment](api-reference.md#has-payment) | No local handler; implicit date-conversion, SQL and remote-link errors propagate. |
| [change_ov_status](api-reference.md#change-ov-status) | NULL customer invokes -20001; delegated errors propagate without local handling. |
| [is_guaarantee](api-reference.md#is-guaarantee) | NO_DATA_FOUND, TOO_MANY_ROWS and other query errors propagate. |

## Explicit transaction boundaries

| Method | Local active behavior |
|---|---|
| [collect_payment](api-reference.md#collect-payment) | Six COMMIT statements in source: two cleanup commits, prepared-list commit, two alternative transfer-tracking commit sites and reachable OK commit; no terminal commit after FID link |
| [do_close_operation](api-reference.md#do-close-operation) | PREP deletion commit and per-candidate RUN commit; ALL selects PREP |
| [do_close_loans_ex](api-reference.md#do-close-loans-ex) | Per-candidate commit; no explicit standalone preparation commit |
| [inst_accounting_data](api-reference.md#inst-accounting-data) | INSERT then COMMIT; no autonomous pragma |
| All other public bodies and private category helper | No explicit active COMMIT or ROLLBACK |

No active explicit ROLLBACK statement was detected in the supplied Body. This is not an atomicity guarantee: external services may commit, and earlier commits persist after later failures. A session COMMIT can include unrelated pending changes.

## Runtime verification matrix (not executed)

| Scenario | Expected source-level assertion / review question |
|---|---|
| ED declared total mismatch and no later exception | Initial diagnostic may be overwritten by OK |
| Standard ED exact group equality | Partial branch can stage full difference |
| Commercial ED exact group equality | Strict comparisons may stage neither branch |
| Commercial ED signed historical payments | Verify second total deduction and component sums independently |
| DD prior credits above/equal/below calculations | EXIT account loop / no branch / detailed correction respectively |
| DD multiple prior ED rows or repeated posted account types | Verify scalar lookup failure and overwrite behavior |
| DD pre-migration multi-contract batch | Verify mutable migration date and retained local values |
| WOFF foreign currency | Reconcile reserve/expense amount units, ordinary/NPL mapping and debit/credit amounts |
| Closed or excluded product court decision | Check common finalization reachability and stop replacement |
| Multi-contract court batch | Verify shared processing FID, journal grouping scope, state reset and status update |
| No posted journal rows | Check downstream collection initialization and history/status |
| Existing open categories with different subcategories | Verify 749/703 any-subcategory gate versus 743/667 exact subcategory |
| Charge-off overlapping rules and ended rows | Verify candidate precedence and historical row mutation |
| Closure ALL versus PREP/RUN | Confirm ALL only prepares; RUN reprocessing and extended marker |
| Collection exact converted equality and FX tracking | Check no-entry path, withdrawal units, committed tracking and posting failure |
| Independent accounting staging | Verify G_DOC_NO, target constraints/triggers, unique contract and commit scope |
| Legacy accessors | Empty aggregate, NULL selector, NLS date conversion and database-link availability |

These scenarios are test design, not observed production failures or passed Oracle tests. Use isolated fixtures with authorized accounting review, not live customer operations.

[← Back to Overview](README.md)
