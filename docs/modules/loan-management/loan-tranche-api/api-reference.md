# LOAN_TRANCHE_API — API Reference

[← Back to Overview](README.md)

**Public API:** 27 declarations (18 procedures and 9 functions). Method signatures are retained from the supplied specification. Only public members are listed.

<a id="api-index"></a>
## API Index

### [Tranche lifecycle](#domain-tranche-lifecycle)

Creates, executes, and consolidates loan tranches.

**Procedures**
- [do_create_tranche](#do-create-tranche)
- [create_tranche](#create-tranche)
- [do_merge_tranche](#do-merge-tranche)

### [Payment schedules](#domain-payment-schedules)

Creates, converts, and evaluates tranche-level repayment plans.

**Procedures**
- [do_payment_plan_creation](#do-payment-plan-creation)
- [do_payment_plan_conversion](#do-payment-plan-conversion)

**Functions**
- [get_plan_payment_amount](#get-plan-payment-amount)
- [get_Annuity_Amount](#get-annuity-amount)

### [Payments and allocation](#domain-payments-and-allocation)

Allocates incoming funds and executes tranche-specific payments.

**Procedures**
- [distribute_payments_between_tranches](#distribute-payments-between-tranches)
- [generate_allocated_payment_list](#generate-allocated-payment-list)
- [do_tranche_operation](#do-tranche-operation)

### [Interest and penalties](#domain-interest-and-penalties)

Calculates interest and derives penalty calculation inputs.

**Procedures**
- [do_int_calculation](#do-int-calculation)
- [do_int_calculation_by_range](#do-int-calculation-by-range)
- [get_pen_info_for_calc](#get-pen-info-for-calc)

### [Overdue and transit](#domain-overdue-and-transit)

Classifies overdue positions and applies overdue/transit corrections.

**Procedures**
- [do_overdue_transit_operation](#do-overdue-transit-operation)
- [ovd_amount_correction](#ovd-amount-correction)

**Functions**
- [get_ovd_trs_oper_type](#get-ovd-trs-oper-type)

### [Dates and loan lookup](#domain-dates-and-loan-lookup)

Retrieves loans and calculates processing, payment, and overdue dates.

**Functions**
- [get_loan_info](#get-loan-info)
- [calculate_date](#calculate-date)
- [get_ovd_date](#get-ovd-date)
- [get_Pym_Startdate](#get-pym-startdate)

### [History and reversal](#domain-history-and-reversal)

Records tranche movements and restores transaction-related state.

**Procedures**
- [create_tranche_history](#create-tranche-history)
- [table_log_operation](#table-log-operation)
- [delete_tranche](#delete-tranche)
- [do_delete_operation](#do-delete-operation)

### [Integration and validation](#domain-integration-and-validation)

Exposes APEX data and validates tranche repayment-plan consistency.

**Procedures**
- [do_plan_control](#do-plan-control)

**Functions**
- [apex_krd2204_2_view](#apex-krd2204-2-view)
- [get_plan_error](#get-plan-error)

---

<a id="domain-tranche-lifecycle"></a>
## Tranche lifecycle

Creates, executes, and consolidates loan tranches.

<a id="do-create-tranche"></a>
#### do_create_tranche

**Type:** Procedure

**Description**

Provides the OAPI-facing transaction wrapper for creating or deleting a tranche through KRD2204. It prepares the transaction header and delegates validation and execution; it is not the lower-level CREATE_TRANCHE implementation.

##### 1. Transaction identity

Initialize local FID as NVL(P_TX_FID, TRN_BROKER.GET_ID), and assign it to the IN OUT parameter before mode-specific processing. The same FID is used for subsequent KRD2204 calls. The method accepts exact CREATE and DELETE modes.

##### 2. CREATE eligibility

Require non-NULL contract number, tranche type and tranche amount. Look up exactly one KRD_TEKLIF_DETAY row by MUKAVELE_NO; lookup exceptions invoke R. Reject WITH_TRANCHE_INFO_YN = N. The predicate does not explicitly reject NULL or other unexpected flag values. There is no direct positive-amount, tranche-term or active-contract validation in this wrapper.

Set KRD2204_0_API.G_CALLER to OAPI and G_TXFID to the local transaction identifier.

##### 3. Interest-commission amount and header

If INT_CALC_METHOD = BY_RANGE and the supplied interest commission is NULL, call LOAN_API.GET_AMOUNT_BY_RANGE with operation TRANCHE, account type INT and NVL(requested tranche amount,0). An explicitly supplied zero is preserved and does not trigger this lookup.

Create the KRD2204 header through APEX_KRD2204_0_API_P.INS_KRD2204_0 with operation TRANCHE, document and memorandum from the contract, allocation type 1, requested tranche amount, type and term, commission amount zero, resolved interest commission, HAS_COM_SCHEDULE = N, STATE = I, IS_EOD_TRN = N and HAS_SCHEDULE_UPD_TYPE = N.

Read the generated header FID from APEX_KRD2204_0_COLL_P.G_NEW_FID, assign KRD2204_0_API.G_FID, and call JUSTDOIT(FID, VALIDATE).

##### 4. DELETE mode

Retrieve GLBL_TRANSACTION.TRN_ID by the local FID. Lookup failures invoke R. Pass the returned TRN_ID to APEX_KRD2204_0_API_P.DEL_KRD2204_0. This branch does not perform the CREATE-specific contract lookup, global assignments or explicit VALIDATE call. If the caller supplies NULL FID, local initialization can generate a fresh one before this lookup; the method does not separately validate that a deletion FID was supplied.

##### 5. Common execution and errors

After the selected mode branch, call KRD2204_0_API.JUSTDOIT with the same transaction FID. Invalid modes invoke R. An outer WHEN OTHERS invokes R with wrapper context and SQLERRM. There is no explicit COMMIT, ROLLBACK or direct INSERT into LOAN_TRANCHE_INFO in this wrapper. Actual validation, tranche creation and reversal are delegated.

##### 6. Source review note

The supplied Body declares the local name L_LOAN_TRANCHE_LIST twice consecutively with the same type (lines 976–977). Both declarations are unused in the shown procedure. The duplicate declaration is recorded as a source-review observation; Oracle compilation was not performed and the PL/SQL is not modified by this documentation.

**Source reference:** supplied current Body lines 968–1057; Specification lines 84–90.

**Signature**

```sql
procedure do_create_tranche(p_contract_no    varchar2 default null,
                              p_tranche_type   varchar2 default null,
                              p_tracnhe_term   varchar2 default null,
                              p_tranche_amount number default null,
                              p_int_com_amount number default null,
                              p_trn_type       in varchar2,
                              p_tx_fid         in out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_contract_no` | IN | Required in CREATE; exact MUKAVELE_NO lookup |
| `p_tranche_type` | IN | Required in CREATE; forwarded to operation header |
| `p_tracnhe_term` | IN | Optional tranche term forwarded without local validation; public spelling retained |
| `p_tranche_amount` | IN | Required non-NULL amount in CREATE; no local positivity test |
| `p_int_com_amount` | IN | Explicit interest commission or derived BY_RANGE amount when NULL |
| `p_trn_type` | IN | Exact CREATE or DELETE operation mode, not I/U/D |
| `p_tx_fid` | IN OUT | IN OUT transaction identifier; allocated when NULL and reused for execution |

**Dependencies:** KRD_TEKLIF_DETAY, GLBL_TRANSACTION, TRN_BROKER, APEX_KRD2204_0_API_P, APEX_KRD2204_0_COLL_P, KRD2204_0_API; [LOAN_API.get_amount_by_range](../loan-api/api-reference.md#get-amount-by-range). See [Dependency register](dependencies.md).

**Errors:** Mandatory CREATE input, contract lookup, disabled tranche flag, deletion transaction lookup or invalid mode invokes R; outer handler adds procedure context. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-tranche-lifecycle)

<a id="create-tranche"></a>
#### create_tranche

**Type:** Procedure

**Description**

Creates tranche master/history data and, when configuration requires it, creates or regenerates a tranche repayment plan. Immediate merge into an existing main tranche is a distinct path from independent or deferred-merge creation. This is the lower-level tranche mutation routine, not the OAPI transaction wrapper DO_CREATE_TRANCHE.

##### 1. Contract and parameter resolution

Assign G_LOAN_INFO from GET_LOAN_INFO(P_DOC_NO), which requires a uniquely matching tranche-enabled contract. Load one KRD_ODEME_PLAN record by document. Resolve one LOAN_TRANCHE_PARAMETERS record with FK_ID = contract COMBINATION_NO and TRANCHE_TYPE = P_TRANCHE_TYPE. Lookup failures invoke R. No explicit check for positive tranche amount, unique P_TX_FID or open contract is performed by this routine.

The selected parameter row controls merge type, schedule creation, grace and term rules, payment day, overdue/interest creation rules and tranche rates.

##### 2. Immediate merge into existing main tranche

When MERGE_TYPE = TRANCHE, look for the document's existing self-linked tranche (TRANCHE_NO = MAIN_TRANCHE_NO). NO_DATA_FOUND is allowed; multiple or other lookup errors invoke R.

If a destination exists, snapshot both its plan and tranche info using P_TX_FID. Call CREATE_TRANCHE_HISTORY with operation TRANCHE, mode I, principal delta P_TRANCHE_AMOUNT, interest delta NVL(P_INT_AMOUNT,0), other movement buckets zero and P_NULL_CALC_ACCESS = Y. This increases destination balances and can close relevant interest residuals.

If that destination has WITH_PAYMENT_PLAN = Y, resolve the current status MAIN type. Save NVL(PAID_AMOUNT,0) and PAID_DATE from the MAIN row on its latest overall plan date, and obtain the latest overall date as schedule end. Determine the rate from NVL(destination INT_RATIO, contract FAIZ_ORAN), overridden to zero for ON_DUE_DAY posting.

##### 3. Regenerate immediate-merge destination plan

Calculate principal start through CALCULATE_DATE using END_DATE as the period token and P_DATE as input. Separately calculate interest start using NVL(parameter INT_CREATION_TYPE,'PYMT_DATE'). Both use the destination maturity/payment day. Call LOAN_API.CREATE_SCHEDULE with original schedule type/periods, P_DATE, these first-payment dates, saved schedule end, destination's original regular principal plus the new tranche amount, original destination interest as remaining interest, destination convention and stop intervals. Pass destination overdue principal only when contract IS_PEN_CALC_ON_INT = Y, otherwise zero.

Delete destination rows on/after P_DATE for mapped MAIN and, only when INT_CALC_METHOD differs from BY_RANGE, mapped INT. Increase REMAIN_AMOUNT on all surviving destination rows by P_TRANCHE_AMOUNT. Insert generated MAIN rows from ODEME_PLAN_TMP; insert generated INT rows only for non-BY_RANGE contracts and when the rate (NULL treated as -1) is nonzero or principal plus interest is positive. No document filter is applied to these temporary SELECTs.

Restore the saved principal paid amount and paid date on the MAIN row(s) at the destination's latest overall plan date; add that paid amount to PAYMENT_AMOUNT and explicitly set IS_CLOSED = N.

##### 4. BY_RANGE interest invoice in immediate-merge path

When the destination has a plan, INT_CALC_METHOD = BY_RANGE and P_INT_AMOUNT > 0, calculate invoice date from the configured INT_CREATION_TYPE using the new transaction date and destination grace/maturity/payment day. Increase a matching mapped INT plan row by the charge and reopen it; insert an open zero-paid INT row if none exists. Check for a same-date MAIN row by issuing a self-assignment UPDATE of PAYMENT_AMOUNT; if none exists, insert a zero-amount open MAIN row for that date.

The direct range-charge invoice occurs inside the existing destination's payment-plan branch. It is not a separate journal posting.

##### 5. Grace, term and merge association

Set the new record's WITH_PAYMENT_PLAN to Y only when SCHEDULE_CREATION_TYPE = TRANCHE. Set grace end to GREATEST(CALCULATE_DATE(parameter GRACE_TYPE, P_DATE, P_DATE, loan maturity, payment day) - 1, P_DATE).

| Configured term | Caller term requirement |
|---|---|
| MANUAL | P_TRACNHE_TERM required and must match uppercase M/D/Y followed by digits; replaces local configured term |
| Other (including NULL) | Non-NULL caller term rejected |

The term validation occurs after immediate-merge destination changes. The original argument, not the resolved configured term, is later written to TERM_TYPE.

For non-NULL MERGE_TYPE, look up the self-linked main tranche again. If one exists and MERGE_TYPE = TRANCHE, retain its number and set MERGE_DATE = P_DATE. If one exists and the merge type is another configured token, clear the new record's MAIN_TRANCHE_NO and calculate its merge date using that token. If none exists, set MAIN_TRANCHE_NO = P_TX_FID (self-linked) without assigning a merge date. With NULL MERGE_TYPE, neither association nor merge date is assigned.

Calculate tranche end through CALCULATE_DATE with the resolved term and END_DATE configuration mode. Its starting date is one month before the calculated PYMT_DATE, with the derived grace end, loan maturity and configured payment day forwarded.

##### 6. Insert new tranche and initial history

Use P_TX_FID both as TX_FID and as the new TRANCHE_NO. Store the original P_TRANCHE_AMOUNT in TRANCHE_AMOUNT. Initialize local regular principal to P_TRANCHE_AMOUNT and interest to NVL(P_INT_AMOUNT,0); if immediately merged into another tranche, set these two live amounts to zero. Insert LOAN_TRANCHE_INFO with the derived dates/association/flags, parameter rates and rules, contract convention and first-calculation offset zero. Other omitted fields depend on the schema.

Insert LOAN_TRANCHE_OPERATION_HISTORY directly with operation TRANCHE and these local principal/interest amounts. This new-row history path does not call CREATE_TRANCHE_HISTORY. For MERGE_TYPE = TRANCHE, return immediately afterward, including when no earlier main tranche existed; the later independent schedule-generation branch is not reached.

Illustration: an existing main tranche with principal 500 receives an immediate-merge draw of 200. Its principal becomes 700; the new tranche record retains original TRANCHE_AMOUNT 200 but its live MAIN_AMOUNT is zero. With no existing destination and non-NULL merge type, the first new record can instead become self-linked with live principal 200.

##### 7. Independent initial schedule

For non-immediate-merge creation with WITH_PAYMENT_PLAN = Y, calculate the initial PYMT_DATE and use it as both principal and interest start. Call LOAN_API.CREATE_SCHEDULE with the new tranche amount, derived maturity, contract day-count convention, original schedule type/periods, remaining interest zero, NO_ZERO return type and contract stop intervals.

The local L_INT_RATIO is not assigned from the parameter or contract in this branch; ON_DUE_DAY explicitly sets it to zero, otherwise it remains NULL on the reachable independent path. The delegated generator determines how NULL is handled. The new master row stores parameter INT_RATIO independently of this schedule argument.

Insert both mapped MAIN and INT plan rows from all ODEME_PLAN_TMP rows, using P_TX_FID as tranche number, zero paid amount, open status and generated remaining principal. The insert does not apply a separate zero-interest or BY_RANGE filter. When WITH_PAYMENT_PLAN = N, no initial plan is inserted here; later creation logic is separate.

##### 8. Transaction and validation boundaries

The method performs direct master/history/plan DML and delegates generation and metadata snapshots. There is no explicit journal request, COMMIT, ROLLBACK, final plan-control call or outer exception handler. The schedule generator's autonomous request log can survive caller rollback. Configuration rules and date calculations can fail after destination changes, so surrounding transaction handling is required. See [do_create_tranche](#do-create-tranche), [do_merge_tranche](#do-merge-tranche), [do_payment_plan_creation](#do-payment-plan-creation) and [delete_tranche](#delete-tranche) for related entry points.

**Source reference:** current Body lines 3422–3972; Specification lines 139–145.

**Signature**

```sql
procedure create_tranche(p_doc_no         in varchar2,
                           p_tranche_type   in varchar2,
                           p_tracnhe_term   in varchar2,
                           p_tranche_amount in number,
                           p_int_amount     in number,
                           p_tx_fid         in number,
                           p_date           in date);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Exact tranche-enabled loan document |
| `p_tranche_type` | IN | Configuration selector within the contract's COMBINATION_NO |
| `p_tracnhe_term` | IN | Required M/D/Y numeric token only for MANUAL term; otherwise must be NULL; original argument stored in TERM_TYPE |
| `p_tranche_amount` | IN | Original tranche amount; added to existing main tranche for immediate merge |
| `p_int_amount` | IN | Initial interest amount (NULL becomes zero for live/history fields); positive BY_RANGE charge may create an invoice |
| `p_tx_fid` | IN | Transaction identity and new tranche number; also links destination snapshots/history |
| `p_date` | IN | Creation/history date and basis for grace, merge, maturity and schedule calculation |

**Dependencies:** KRD_TEKLIF_DETAY, KRD_ODEME_PLAN, LOAN_TRANCHE_PARAMETERS, LOAN_TRANCHE_INFO, LOAN_TRANCHE_OPERATION_HISTORY, LOAN_TRANCHE_PAYMENT_PLAN, ODEME_PLAN_TMP, LOAN_API; [get_loan_info](#get-loan-info), [calculate_date](#calculate-date), [table_log_operation](#table-log-operation), [create_tranche_history](#create-tranche-history). See [Dependency register](dependencies.md).

**Errors:** Contract/schedule/parameter lookup failures, duplicate main tranche or incompatible manual-term argument invoke application errors; other DML and delegated failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-tranche-lifecycle)

<a id="do-merge-tranche"></a>
#### do_merge_tranche

**Type:** Procedure

**Description**

Moves eligible unmerged tranche balances into an existing main tranche and, when the destination has payment-plan support, consolidates historical installments and regenerates the future schedule. The merge is internal to tranche balances; the active wrapper does not create a loan-level journal.

##### 1. Candidate selection

Join LOAN_TRANCHE_INFO to KRD_TEKLIF_DETAY by document. Require active contract, MERGE_DATE <= P_DATE, MAIN_TRANCHE_NO IS NULL and a strictly positive sum of MAIN, MAIN_TRS, INT, INT_TRS, OVD_MAIN, OVD_INT, OVD_CALC_INT, TRS_CALC_INT and PEN_MAIN amounts. The sum uses no NVL; NULL components can exclude a row. INT_VIRT is not included in this eligibility sum. Optional P_DOC_NO uses equality to NVL.

##### 2. Resolve destination and take snapshots

Allocate a FID, load the loan through GET_LOAN_INFO and retrieve one KRD_ODEME_PLAN row. Find the destination LOAN_TRANCHE_INFO row for which TRANCHE_NO = MAIN_TRANCHE_NO. Multiple matches and other lookup failures invoke R; NO_DATA_FOUND is swallowed. The destination record is not explicitly cleared before this lookup on each iteration.

Before testing whether the destination tranche number is non-NULL, log both destination and source in LOAN_TRANCHE_PAYMENT_PLAN and LOAN_TRANCHE_INFO with the same transaction FID. TABLE_LOG_OPERATION requires a non-NULL tranche number. Thus absence of a destination is not an explicitly supported no-op path, despite the swallowed lookup exception.

##### 3. Transfer balances

When the destination number is non-NULL, call CREATE_TRANCHE_HISTORY twice in I mode: CLOSE for source, with the negation of its ten balance buckets, and MERGE for destination, with the original signed values. Both calls set P_NULL_CALC_ACCESS = Y, which moves an existing calculation-access date to the previous logical day. The shared history method applies the signed changes and closes interest residuals for affected principal bases.

Example: source MAIN 300 and INT 15, destination MAIN 700 and INT 20, other buckets zero, produce source MAIN/INT zero and destination MAIN 1000, INT 35. The total across the two tranches is preserved by this arithmetic. The procedure does not explicitly delete the source tranche information row or set its MAIN_TRANCHE_NO.

##### 4. Generate the combined plan

Only if destination WITH_PAYMENT_PLAN = Y, resolve the status-mapped MAIN account type. Read the paid amount from the MAIN row on the latest plan date of the destination (latest date is over all its plan types). Read the same latest date as schedule end. Determine rate as NVL(destination INT_RATIO, contract FAIZ_ORAN); set to zero for source's projected PLAN_INT_POSTING_TYPE = ON_DUE_DAY. Calculate the next payment date from P_DATE using NEXT_PYMT_DATE and destination payment day/maturity.

Call LOAN_API.CREATE_SCHEDULE with the original schedule number and periods from KRD_ODEME_PLAN, P_DATE as start, next date for principal and interest, latest schedule date as end, combined regular principal, combined regular interest as remaining interest, destination convention and stop intervals from LOAN_API. This is a regular-principal/interest regeneration, not a sum of all overdue and transit balances.

##### 5. Consolidate and replace schedule rows

For each source row with PLAN_DATE < P_DATE, update a matching destination row of the same document/date/account type by adding scheduled, paid and remaining amounts, and set IS_CLOSED to LEAST(existing, source). Insert a copied row with destination tranche number if no match exists. The existing-row UPDATE does not overwrite the date markers.

Delete all source-plan rows and all destination-plan rows on/after P_DATE. Insert the generated ODEME_PLAN_TMP principal and interest rows, mapped to the current loan status. The principal SELECT is unfiltered; the interest SELECT retains rows when the effective rate is nonzero (NULL treated as -1) or principal plus interest is positive. Neither SELECT restricts the temporary rows by document. Generated rows use zero paid amount, open status and remaining principal; omitted fields depend on the schema.

Restore the previously read principal paid amount onto the MAIN row(s) at the destination's latest overall plan date, adding it to PAYMENT_AMOUNT. There is no separate affected-row check. Temporary workspace isolation matters.

##### 6. Control and transaction boundary

Call LOAN_API.DO_PLAN_CONTROL for the source document after the merge logic. The explicit MERGE_TRANCHE loan-level history call is commented out; tranche history remains active. There is no explicit journal request, COMMIT, ROLLBACK or outer exception handler. The schedule engine's autonomous logging has its own transaction boundary. No claim is made that a successful static review proves runtime balance or reversal consistency.

**Source reference:** current Body lines 3125–3420; Specification lines 92–93.

**Signature**

```sql
procedure do_merge_tranche(p_doc_no varchar2 default null,
                             p_date   date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Optional contract document filter |
| `p_date` | IN | Merge eligibility cutoff, history date and historical/future schedule boundary |

**Dependencies:** LOAN_TRANCHE_INFO, KRD_TEKLIF_DETAY, KRD_ODEME_PLAN, LOAN_TRANCHE_PAYMENT_PLAN, ODEME_PLAN_TMP, TRN_BROKER, LOAN_API; [get_loan_info](#get-loan-info), [table_log_operation](#table-log-operation), [create_tranche_history](#create-tranche-history), [calculate_date](#calculate-date). See [Dependency register](dependencies.md).

**Errors:** Missing schedule header, ambiguous destination or invalid snapshot identity invokes R; other query, DML and delegated errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-tranche-lifecycle)

---

<a id="domain-payment-schedules"></a>
## Payment schedules

Creates, converts, and evaluates tranche-level repayment plans.

<a id="do-payment-plan-creation"></a>
#### do_payment_plan_creation

**Type:** Procedure

**Description**

Creates payment plans for eligible tranches. Selects tranche-enabled loans in specified branch/date/document scope and iterates tranche info. Uses configured schedule creation type and temporary schedule rows to produce payment-plan entries, transaction metadata and history.

**Signature**

```sql
procedure do_payment_plan_creation(p_date   date default glbl.getsysdate,
                                     p_min_id number default 0,
                                     p_max_id number default 9999,
                                     p_doc_no varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Effective processing date (default: logical system date where declared). |
| `p_min_id` | IN | Lower branch/processing range boundary. |
| `p_max_id` | IN | Upper branch/processing range boundary. |
| `p_doc_no` | IN | Loan document number identifying the target loan. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 3982–4215.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-schedules)

<a id="do-payment-plan-conversion"></a>
#### do_payment_plan_conversion

**Type:** Procedure

**Description**

Processes active, tranche-enabled loans marked for schedule conversion where `SCHEDULE_CONVERSION_DATE` is no later than the computed next-working-day boundary. It joins the loan master to its base repayment plan and product settings, registers an EOD `PLAN_CONVERSION` transaction, and requires a unique `PENDING` conversion mapping in `PKRD_ODETIP_PR`. It retrieves the target `LOAN_SCHEDULE_TYPES` record and applies the converted schedule and corresponding tranche plan changes. Missing or duplicate mappings are reported explicitly.

**Signature**

```sql
procedure do_payment_plan_conversion(p_date   date default glbl.getsysdate,
                                       p_doc_no varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Effective processing date (default: logical system date where declared). |
| `p_doc_no` | IN | Loan document number identifying the target loan. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 4215–4472.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-schedules)

<a id="get-plan-payment-amount"></a>
#### get_plan_payment_amount

**Type:** Function

**Description**

Returns the nonnegative aggregate of unpaid, open tranche-plan installments through an inclusive reference date. The active query uses explicit JOIN and optional OR filters; the earlier NVL-based query is commented out.

##### 1. Document and configuration

Read LOAN_TRANCHE_PAYMENT_PLAN A joined to LOAN_ACC_TYPES_PR P by ACC_TYPE with P.HAS_PAYMENT_PLAN_YN = Y. Require A.DOC_NO = P_DOC_NO and A.IS_CLOSED = N. No contract-status, account-balance or grace-payment predicate appears in this query.

##### 2. Optional selectors and date cutoff

| Parameter | Behavior |
|---|---|
| P_TRANCHE_NO non-NULL | Exact tranche equality |
| P_TRANCHE_NO NULL | No tranche restriction |
| P_ACC_TYPE non-NULL | Exact account-type equality |
| P_ACC_TYPE NULL | No account-type restriction beyond the join |
| P_DATE | Include PLAN_DATE <= P_DATE; defaults to GLBL.GETSYSDATE |

The active OR predicates differ from equality-to-NVL when a stored tranche identifier is NULL. The literal ALL is not a wildcard for the account selector. Passing NULL as the document or date does not broaden that filter.

##### 3. Amount calculation

For every qualifying row, compute NVL(PAYMENT_AMOUNT,0) - NVL(PAID_AMOUNT,0), sum the values, default an empty sum to zero, then return GREATEST(0,total). Individual negative rows are not independently clamped.

For example, assume two open MAIN rows for tranche 1 have 100 and 50 unpaid, and one open MAIN row for tranche 2 has 70 unpaid, all before the cutoff. Tranche 1 returns 150, while NULL tranche returns 220. A future or closed row is excluded. This is a hypothetical arithmetic example.

##### 4. Relationship and side effects

LOAN_API.GET_PLAN_PAYMENT_AMOUNT delegates here with P_TRANCHE_NO = NULL when the contract's tranche flag is Y. The standard and tranche tables are distinct. This query returns scheduled outstanding debt, not an accounting balance or executed collection. No direct DML, COMMIT, ROLLBACK or local exception handler.

**Source reference:** supplied current LOAN_TRANCHE_API Body lines 4473–4506; Specification lines 52–56.

**Signature**

```sql
function get_plan_payment_amount(p_doc_no     in varchar2,
                                   p_tranche_no In number,
                                   p_date       in date default glbl.getsysdate,
                                   p_acc_type   in varchar2 default null)
    return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Exact loan document number |
| `p_tranche_no` | IN | Exact tranche number; explicitly NULL selects all qualifying tranches |
| `p_date` | IN | Inclusive plan-date cutoff, default logical date |
| `p_acc_type` | IN | Exact account type; NULL permits all configured plan-enabled types |

**Returns:** NUMBER: nonnegative aggregate outstanding amount, zero when no rows qualify.

**Dependencies:** LOAN_TRANCHE_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, GLBL.GETSYSDATE; [LOAN_API standard/delegating accessor](../loan-api/api-reference.md#get-plan-payment-amount). See [Dependency register](dependencies.md).

**Errors:** No explicit business error; SQL failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-schedules)

<a id="get-annuity-amount"></a>
#### get_Annuity_Amount

**Type:** Function

**Description**

Returns the combined scheduled principal and interest amount on the earliest qualifying future tranche-plan date. It is an installment accessor, not an annuity formula.

##### 1. Determine the first qualifying future date

Capture GLBL.GETSYSDATE. Search LOAN_TRANCHE_PAYMENT_PLAN joined to LOAN_ACC_TYPES_PR by account type, requiring exact document, optional tranche filter TRANCHE_NO = NVL(P_TRANCHE_NO,TRANCHE_NO), account group MAIN or INT, HAS_PAYMENT_PLAN_YN = Y and IS_CLOSED = N. Require PLAN_DATE strictly greater than the logical date.

| P_RETURN_TYPE | Date-search amount condition |
|---|---|
| NO_ZERO (default) | NVL(PAYMENT_AMOUNT,0) > 0 |
| WITH_ZERO | NVL(PAYMENT_AMOUNT,0) >= 0 |
| Other or NULL | Neither condition matches |

Choose MIN(PLAN_DATE) across qualifying rows. This filter considers the original scheduled amount, not unpaid outstanding amount. Explicit NULL tranche combines eligible non-NULL tranche numbers in the date search.

##### 2. Sum the selected installment

On the selected date, sum PAYMENT_AMOUNT across all matching open MAIN/INT plan rows with payment-plan support. The outer query does not repeat the NO_ZERO/WITH_ZERO amount condition, so zero or negative rows on that selected date may contribute. No deduction of PAID_AMOUNT or nonnegative clamp is applied. When the sum is NULL, return zero.

For example, suppose the earliest future date has principal 100 and interest 10, of which principal 20 is already paid. The returned combined scheduled amount is 110, not the outstanding amount 90. If the earlier date contains only zero-amount rows, NO_ZERO may select a later date, while WITH_ZERO can select the zero date. These are illustrative inputs.

##### 3. Effects

No direct DML, COMMIT, ROLLBACK or local exception handler. See [get_plan_payment_amount](#get-plan-payment-amount) for the distinct due-outstanding aggregate, and [LOAN_API.get_Annuity_Amount](../loan-api/api-reference.md#get-annuity-amount) for the standard-loan accessor.

**Source reference:** supplied current Body lines 2833–2865; Specification lines 120–123.

**Signature**

```sql
Function get_Annuity_Amount(p_Doc_No      In Varchar2,
                              p_tranche_no  In number,
                              p_return_type In varchar2 default 'NO_ZERO')
    Return Number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_Doc_No` | IN | Exact loan document |
| `p_tranche_no` | IN | Optional exact tranche selector; NULL combines qualifying non-NULL tranche identifiers |
| `p_return_type` | IN | NO_ZERO searches positive scheduled amounts; WITH_ZERO also permits zero; outer sum includes all qualifying rows on selected date |

**Returns:** NUMBER combined scheduled MAIN/INT installment on earliest qualifying future date; zero for NULL aggregate.

**Dependencies:** LOAN_TRANCHE_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, GLBL.GETSYSDATE. See [Dependency register](dependencies.md).

**Errors:** No explicit business error; query errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-schedules)

---

<a id="domain-payments-and-allocation"></a>
## Payments and allocation

Allocates incoming funds and executes tranche-specific payments.

<a id="distribute-payments-between-tranches"></a>
#### distribute_payments_between_tranches

**Type:** Procedure

**Description**

Combines unpaid payable payment-plan rows with tranche balance components and account-type settings. It orders candidate amounts by configured allocation order, due date and tranche/payment priorities, then assigns positive requested payments subject to each candidate's remaining amount. The output associates allocations with tranche numbers and marks future MAIN payments for schedule updates.

**Signature**

```sql
procedure distribute_payments_between_tranches(p_doc_no       in varchar2,
                                                 p_loan_status  in varchar2,
                                                 p_payment_list in loan_api.g_loan_accounts_tab,
                                                 p_final_list   out loan_api.g_loan_accounts_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_loan_status` | IN | Loan status governing processing rules. |
| `p_payment_list` | IN | Payment account collection input. |
| `p_final_list` | OUT | Output collection of tranche-assigned payment rows. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 4506–4711.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-payments-and-allocation)

<a id="generate-allocated-payment-list"></a>
#### generate_allocated_payment_list

**Type:** Procedure

**Description**

Produces allocation records for one tranche. Uses requested amount, operation, loan status and tranche account list; delegates shared allocation ordering to loan_api.generate_allocated_payment_list and builds tranche-specific resulting account collection.

**Signature**

```sql
procedure generate_allocated_payment_list(p_doc_no        in varchar2,
                                            p_tranche_no    in number,
                                            p_oper_type     in varchar2,
                                            p_loan_status   in varchar2,
                                            p_pym_amount    in number,
                                            p_loan_accounts in loan_api.g_loan_accounts_tab,
                                            p_payment_list  out loan_api.g_loan_accounts_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_oper_type` | IN | Operation category or operation identifier. |
| `p_loan_status` | IN | Loan status governing processing rules. |
| `p_pym_amount` | IN | Payment amount to allocate. |
| `p_loan_accounts` | IN | Loan-account records used or updated by processing. |
| `p_payment_list` | OUT | Payment account collection input. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 4711–4811.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-payments-and-allocation)

<a id="do-tranche-operation"></a>
#### do_tranche_operation

**Type:** Procedure

**Description**

Orchestrates allocate/payment operation on tranche. Accepts IN OUT account and tranche collections, dispatches ALLOCATE or PAYMENT processing, synchronizes tranche amounts and optional schedule-update parameters, reporting which schedules require update; validates operation type and total allocation.

**Signature**

```sql
procedure do_tranche_operation(p_oper_type           in varchar2,
                                 p_tx_fid              in number,
                                 p_doc_no              in varchar2,
                                 p_tranche_no          in number,
                                 p_trn_amount          in number,
                                 p_schedule_upd_type   in out number,
                                 p_has_schedule_update out varchar2,
                                 p_loan_accounts       in out loan_api.g_loan_accounts_tab,
                                 p_loan_tranche        in out g_loan_tranche_tab,
                                 p_process             in varchar2 default 'ALLOCATE',
                                 p_schedule_parametrs  create_schedule_parametrs%rowtype default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_oper_type` | IN | Operation category or operation identifier. |
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_trn_amount` | IN | Operation amount. |
| `p_schedule_upd_type` | IN OUT | Schedule update type, which may be modified. |
| `p_has_schedule_update` | OUT | Outputs whether a schedule update is required. |
| `p_loan_accounts` | IN OUT | Loan-account records used or updated by processing. |
| `p_loan_tranche` | IN OUT | Tranche collection updated by the operation. |
| `p_process` | IN | Processing stage (default ALLOCATE). |
| `p_schedule_parametrs` | IN | Schedule generation settings passed to the tranche operation; optional CREATE_SCHEDULE_PARAMETRS row. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 5335–5565.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-payments-and-allocation)

---

<a id="domain-interest-and-penalties"></a>
## Interest and penalties

Calculates interest and derives penalty calculation inputs.

<a id="do-int-calculation"></a>
#### do_int_calculation

**Type:** Procedure

**Description**

Calculates ordinary, transit, overdue and penalty interest for tranche-enabled loans using daily calculation windows, tranche principal buckets, day-count configuration and residual handling. It accumulates monetary results per loan for posting, with additional penalty correction across tranches.

##### 1. Processing context and eligible contracts

Use P_DATE as logical calculation date L_SYSDATE. Resolve next working day, previous working day, global INT_CALC_AT and caller INT_CALCULATION. The final control date is LEAST(next working day,LAST_DAY(P_DATE)+1). Uppercase P_EOD_SOD for the date helper; retain original input for other calls. The payment-date-list staging block and the online-credit-block exclusion are commented out.

Select active contracts with WITH_TRANCHE_INFO_YN = Y, KREDIT_KHAT not TO, product not 50001, nonzero sum of NVL(contract interest rate,0) and NVL(penalty rate,0), at least one calculation flag Y, and last calculation access earlier than P_DATE (NULL defaults to P_DATE-1). Exclude EOD_PROGRAMS_EXCEPTION records matching branch/customer/main account with NVL(OPER_TABLE,'LI') = LI. Apply optional document and branch bounds (NULL defaults 0 and 999999, unlike the declared upper default 999999999). Product config is outer-joined.

For each loan delete earlier batch errors, require both calculation flags non-NULL, product present, non-working-day setting 1 or 2, and maximum penalty amount not exactly zero. Initialize metadata workspace, journal collection, FID and loan accumulators. The explicit checks are not a comprehensive validation of configuration.

##### 2. Select tranches and initial rates

Read tranche info for the document, optionally matching P_TRANCHE_NO; require GRACE_END_DATE <= next working day minus one. Select rows with nonzero sum of regular principal, transit principal, overdue principal and interest, and nonzero sum of effective interest/penalty rates. The interest balance in this sum is not NVL-normalized. Iterate by tranche number.

Interest rate = NVL(tranche INT_RATIO,contract rate) × interest-flag factor × INT_CALC_METHOD BY_RATIO factor. Penalty rate independently uses NVL(tranche PEN_INT_RATIO,contract penalty rate) × penalty-flag factor × PEN_CALC_METHOD BY_RATIO factor. A rate whose flag/method is not enabled becomes zero, subject to Oracle NULL arithmetic. The selected penalty principal is zero when at/after maturity and loan-wide SUM(OVD_MAIN_AMOUNT) <= product overdue minimum; otherwise use the tranche's NVL(overdue principal,0).

If days since tranche LAST_CALC_ACCESS_DATE exceed configured MAX_NON_CALC_DAYS_COUNT and principal buckets are nonzero, invoke R. Generate dates with LOAN_API.GET_INTEREST_CALC_DATES, using tranche access date, normalized phase and global INT_CALC_AT. This delegate uses its own business-date context. Initialize previous and last calculation dates from tranche values (NULL defaults to P_DATE-1).

For IS_PEN_CALC_ON_INT = Y before loan maturity, add overdue principal into the working MAIN balance and zero the working overdue principal; this adjustment does not explicitly recompute the previously selected penalty-principal field.

##### 3. Rate stops and daily convention

Process calculation dates on/after the tranche grace end. Reset daily result variables and rates. Look up one INT/ALL stop interval containing LEAST(calculation date,loan maturity). When CALC_INT_IN_STOP = N set interest rate to zero; otherwise retain tranche rate, remember the stop flag and end date. A matching PEN/ALL interval sets penalty rate to zero. Missing intervals are accepted; duplicate or other lookup errors invoke R. The active code reads stop configuration, not an independent flow-rate table in this loop.

Call LOAN_API.GET_INTEREST_CALC_INFO separately for INT and PEN, using the contract's interest convention, respective rate periodicity, previous calculation date and current date; P_PYMT_DAY = 0. Receive day count and year-day count for each. Other date-fraction calls below use the tranche convention, which need not be identical.

##### 4. Initial grace-period interest and plan effects

On the exact tranche grace-end date, calculate additional grace interest as ROUND(working MAIN × rate/100 / interest-year-days × GLBL_FAIZ.DAYS_BETWEEN2(grace end,tranche transaction date,tranche convention),2). This is calculated before the subsequent plan deduction.

When WITH_PAYMENT_PLAN = Y, sum outstanding open MAIN and INT plan rows for the tranche. For MAIN, use original plan date when grace-in-transit is Y; otherwise use CALCULATE_DATE with the tranche overdue rule. Select MAIN when GREATEST(effective main plan date,TRUNC(P_DATE,'MM')) equals the calculation date. Select INT when its plan date equals calculation date + 1. Capture the latest qualifying interest date and subtract due MAIN amount from the working principal, without a nonnegative clamp.

##### 5. Daily amounts

Let d/Y denote the interest day count divided by year-day count, and dp/Yp the penalty fraction. Before residual processing:

| Amount | Active formula / gate |
|---|---|
| INT | Working MAIN × interest rate/100 × d/Y |
| TRS_CALC_INT | Transit principal × interest rate/100 × d/Y, if transit principal and rate positive and stop flag N |
| OVD_CALC_INT | Working overdue principal × interest rate/100 × d/Y + special-day accrual, if overdue principal and rate positive and stop flag N |
| PEN_MAIN | Selected penalty principal × penalty rate/100 × dp/Yp, if principal and rate positive and stop flag N |

Special-day accrual is derived from open OVD_MAIN plan rows transferred on the applicable EOD date or prior working day for SOD. The code checks intervening nonworking-day gaps and sums unpaid installment × interest rate/100 × GLBL_FAIZ.DAY_COUNT_BASIS_NEW(plan date,phase-specific endpoint,tranche convention). The local special-day amount is not reset in every daily iteration when the gap branch is skipped, so its value can carry over; this is a source-review observation rather than a runtime finding.

When maximum penalty calculation period is configured, calculate age as the greater of NVL(calculation date - GET_OVD_DATE(document,OVD_MAIN,date),0) and the corresponding OVD_INT age. Cap penalty days at LEAST(GREATEST(max days - age,0),original penalty days). The age query is document-wide, not tranche-specific. Preserve raw computed penalty as PEN_MAIN_AMOUNT_REAL.

Illustration: MAIN 1000, transit 200, overdue 100, annual interest 12%, penalty 36%, one day on 360 basis, no grace adjustment, stops, special days or caps, give raw ordinary interest 0.3333..., transit interest 0.0666..., overdue interest 0.0333... and penalty 0.10. Final booked values depend on the residual routine and configured limits.

##### 6. Residual treatment, due-day posting and virtual interest

Call LOAN_API.LOAN_INT_DIFF_OPERATION in INS mode separately for INT/MAIN, TRS_CALC_INT/MAIN_TRS, OVD_CALC_INT/OVD_MAIN and PEN_MAIN/OVD_MAIN. Supply tranche number as P_DOC_NO, FID zero, calculation date, original amount and original P_EOD_SOD. The INT call additionally receives selected interest date, due plan amount and working interest balance; others pass NULL for these three fields. Returned calculation amounts replace the daily values.

If GREATEST(adjusted penalty,NVL(minimum penalty,0)) = 0, reset raw penalty to zero. Increase working interest balance by adjusted ordinary interest and additional grace interest. For PLAN_INT_POSTING_TYPE = ON_DUE_DAY with non-NULL selected interest date, allocate/reuse FID and call LOAN_API.POST_INT_AMOUNT_TO_PLAN for the current status-mapped INT type, tranche and full working interest amount.

For stop flag Y, move adjusted regular interest into INT_VIRT and set ordinary interest to zero. At the stop-end date the local flag is reset to N after that movement. Due-day posting and working interest accumulation precede this virtual-interest diversion in the active sequence.

##### 7. Tranche history and date metadata

If any ordinary/grace/transit/overdue/penalty/virtual/raw penalty result is positive, allocate/reuse one loan FID, update local last calculation date, log LOAN_TRANCHE_INFO once per tranche during the positive-result path and call CREATE_TRANCHE_HISTORY in I mode for the actual calculation date. Pass the ordinary amount plus grace amount, calculated overdue/transit interest, adjusted penalty, virtual interest and raw penalty. Register tranche LAST_INT_CALC_DATE through LOAN_API.ADD_COLUMN_UPDATE, and accumulate the amounts into separate loan sums including grace interest and raw penalty.

If the positive gate fails and one of the tested monetary amounts is negative, invoke R. This is not a per-component sign validation when another amount is positive. Advance the previous calculation date on every date iteration, including a date skipped before grace end. After each tranche register LAST_CALC_ACCESS_DATE old/new values. The inner exception handler calls R with tranche number and SQLERRM.

##### 8. Loan-wide penalty bounds and distribution

If total raw penalty > 0, reset the posting penalty sum. Group LOAN_TRANCHE_OPERATION_HISTORY rows with positive PEN_MAIN_AMOUNT_REAL by actual TRN_DATE and shared FID. Take SUM(PEN_MAIN_AMOUNT), apply GREATEST(sum,NVL(product min,0)), then LEAST(result,product max) when max is non-NULL. When changed, invoke private PEN_MAIN_CORRECTION. Add corrected daily totals to the loan posting sum.

The private helper calculates each row's coefficient as ROUND(raw penalty / SUM(raw penalty) OVER(),2), ordered by tranche number, restricted by date/FID and positive raw amount. Allocate LEAST(ROUND(coefficient × corrected daily total,2),remaining total) to each nonmaximal tranche number; the maximal tranche receives the remaining amount. Update the history penalty and corresponding LOAN_TRANCHE_INFO.PEN_MAIN_AMOUNT by the difference, keyed by tranche number. This is the source's rounded coefficient/residual allocation; duplicate maximal tranche rows are not explicitly excluded.

Illustration: raw daily values 2 and 3, adjusted values 2 and 3, configured minimum 10 and maximum 20, produce daily target 10. Coefficients 0.40 and 0.60 give allocations 4 and 6, with the latter receiving the remainder. These figures are hypothetical, not database tests.

##### 9. Loan-level journals and metadata

Construct posting candidates for nonzero sums of INT (ordinary), INT (grace, distinct description), TRS_CALC_INT, OVD_CALC_INT, PEN_MAIN and INT_VIRT. Map from NORM to current status. Join loan accounts, GL_SEGMENT_DEFINE, valid LOAN_INT_CALC_PARAMETERS and contract; require parameter IS_VIRTUAL_CALC equal to contract CALC_INT_IN_STOP. Resolve counter account through LOAN_API.GET_GL_ACC_FROM_MATRIX (base OVD_MAIN for OVD_MAIN source, otherwise MAIN). A missing counter on a selected row invokes R; a missing join row is not independently asserted.

Create a debit to the loan account and equal credit to the counter account (subaccount 9000 + currency), with configured segment values and LOAN_REPORT_API description. Register contract LAST_INT_CALC_DATE and LAST_CALC_ACCESS_DATE via ADD_COLUMN_UPDATE using the local last/previous dates at loan-loop completion; these are not a separate aggregate over every tranche date. Finalize additional information. If entries exist, call DO_JOURNAL_ENTRY in POST/EOD mode and CREATE_LOAN_HISTORY in I mode dated P_DATE with additional EOD_SOD.

##### 10. Plan control, failure isolation and limits

Invoke LOAN_API.DO_PLAN_CONTROL with P_DATE for exact original P_EOD_SOD = S, otherwise the earlier of next working date and next month start. Commit the loan iteration. On exception, rollback and log a batch error with FID, P_DATE, operation, P_MIN_ID and document. Early errors can occur before local FID reset. Finally invoke HAS_BATCH_ERROR for the request scope. Prior committed loans are not undone by subsequent rollback. Configuration, helper semantics and runtime accounting remain to be validated in Oracle; no source changes are made.

**Source reference:** current Body lines 1778–2657; private PEN_MAIN_CORRECTION lines 253–310; Specification lines 107–112.

**Signature**

```sql
procedure do_int_calculation(p_min_id     number default 0,
                               p_max_id     number default 999999999,
                               p_doc_no     in varchar2 default null,
                               p_tranche_no in number default null,
                               p_eod_sod    in varchar2,
                               p_date       in date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch bound, NULL becomes zero; used by batch-error utilities |
| `p_max_id` | IN | Inclusive upper branch bound; explicitly NULL becomes 999999 |
| `p_doc_no` | IN | Optional loan document selector |
| `p_tranche_no` | IN | Optional tranche filter within selected contracts |
| `p_eod_sod` | IN | Phase normalized for calculation dates, original value used in residual/history/control branches |
| `p_date` | IN | Calculation reference date, loan history date and final control-date basis |

**Dependencies:** KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, EOD_PROGRAMS_EXCEPTION, LOAN_TRANCHE_INFO, LOAN_TRANCHE_PAYMENT_PLAN, LOAN_STOP_RATIO_INFO, LOAN_TRANCHE_OPERATION_HISTORY, LOAN_ACC_TYPES_PR, LOAN_INT_CALC_PARAMETERS, CS_ACCOUNT, GL_SEGMENT_DEFINE, GLBL_FAIZ, GLBL_TARIH, TRN_BROKER, LOAN_REPORT_API, GNI_UTILITY, LOAN_API; [get_ovd_date](#get-ovd-date), [calculate_date](#calculate-date), [create_tranche_history](#create-tranche-history), [table_log_operation](#table-log-operation). See [Dependency register](dependencies.md).

**Errors:** Invalid loan configuration, excessive uncalculated days, ambiguous stop lookup, negative result under the negative branch or missing selected counter invokes R. Per-loan exception triggers rollback and batch error logging. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-interest-and-penalties)

<a id="do-int-calculation-by-range"></a>
#### do_int_calculation_by_range

**Type:** Procedure

**Description**

Calculates interest by configured amount range for eligible tranche-enabled contracts, rather than applying a daily rate formula. It records the selected charge on the main tranche and requests loan-level accounting.

##### 1. Loan selection and processing window

Use P_DATE as the calculation date and obtain the next working date through GLBL_TARIH.SONRAKI_ISGUNU. Resolve the INT_CALCULATION caller at initialization. Join KRD_TEKLIF_DETAY and KRD_TESIS by document. Require KDATE IS NULL, WITH_TRANCHE_INFO_YN = Y, INT_CALC_METHOD = BY_RANGE, and NVL(LAST_INT_COM_CALC_DATE,P_DATE-1) < P_DATE. Apply the optional document and inclusive branch bounds (NULL defaults 0 and 999999). At least one linked CS_ACCOUNT in configured MAIN or OVD_MAIN group must have a nonzero signed net balance including daily movements. There is no explicit EOD exemption predicate in this cursor.

##### 2. Determine eligible tranche and exposure

Reset the metadata workspace, FID, charge and journal collection for each loan. Select tranche rows whose own last interest-commission calculation date is earlier than P_DATE (NULL defaults to P_DATE-1). Derive their overdue and invoice dates using CALCULATE_DATE with OVERDUE_TYPE and INT_CREATION_TYPE respectively. Both calls receive the tranche grace end, payment day and loan maturity.

Calculate loan-level exposure as a window sum over document:

`Exposure = sum(NVL(MAIN_AMOUNT,0) + NVL(OVD_MAIN_AMOUNT,0) - future-grace deduction)`

The deduction is the tranche's original TRANCHE_AMOUNT when GRACE_END_DATE > P_DATE, otherwise zero. The window is evaluated before filtering to the main tranche. Select only TRANCHE_NO = MAIN_TRANCHE_NO, positive exposure, and calculated overdue date between P_DATE and next working date minus one. Exclude a row when LEAST(overdue date, loan maturity) falls in an INT or ALL stop interval, without examining CALC_INT_IN_STOP. Reject multiple selected rows and WOFF status through R.

##### 3. Charge determination

Call LOAN_API.GET_AMOUNT_BY_RANGE with operation INT_CALCULATION, account type INT and the calculated loan exposure. This is a configured range lookup, not exposure multiplied by an annual percentage. See [LOAN_API.get_amount_by_range](../loan-api/api-reference.md#get-amount-by-range).

Illustration: regular and overdue principal of 800 and 200 on eligible tranche rows, with a future-grace deduction of 300, yield exposure 700. If the configured range lookup returns 15, the charge is 15. Actual ranges must be obtained from configuration; no tariff is assumed.

A negative returned charge invokes R; zero or NULL skips the charge branch and does not advance the tranche's commission date in this method.

##### 4. Snapshot, history and invoice

For a positive charge, allocate/reuse the loan's transaction FID. Log LOAN_TRANCHE_INFO and LOAN_TRANCHE_PAYMENT_PLAN before changes. Create I-mode tranche history with EOD_SOD = E and INT_AMOUNT equal to the charge, increasing the stored tranche interest bucket. Update the exact INT plan row for the selected document, tranche and new invoice date: PAYMENT_AMOUNT = existing amount + charge, IS_CLOSED = N. When no row is affected, insert an open INT installment with charge, zero paid amount and remaining principal equal to the selected main tranche's regular plus overdue principal. The account type is literal INT, not status-mapped. Update LAST_INT_COM_CALC_DATE on the selected tranche.

##### 5. Accounting and loan-level calculation date

If the charge is positive at loan-loop completion, debit the facility interest subaccount and credit the GL matrix INT_INCOME account resolved with base MAIN, using subaccount 9000 + currency ID on the credit side. Debit and credit amounts both equal the charge; descriptions come from LOAN_REPORT_API. Call LOAN_API.DO_JOURNAL_ENTRY in POST/EOD mode. Register the loan's LAST_INT_COM_CALC_DATE old/new values with ADD_COLUMN_UPDATE, finalize mapped changes, then create I-mode loan history for INT_CALCULATION with the same FID.

##### 6. Transaction scope

No explicit COMMIT, ROLLBACK or batch-error table handling. The per-loan exception handler invokes R with document and SQLERRM. Accounting and mapped-update behavior depend on the delegated routines. No runtime posting or configuration verification is claimed.

**Source reference:** current Body lines 1058–1298; Specification lines 79–82.

**Signature**

```sql
Procedure do_int_calculation_by_range(p_min_id number default null,
                                        p_max_id number default null,
                                        p_doc_no in varchar2 default null,
                                        p_date   in date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch bound; NULL becomes 0 |
| `p_max_id` | IN | Inclusive upper branch bound; NULL becomes 999999 |
| `p_doc_no` | IN | Optional loan selector |
| `p_date` | IN | Calculation reference date and start of invoice eligibility window |

**Dependencies:** KRD_TEKLIF_DETAY, KRD_TESIS, CS_ACCOUNT, LOAN_ACC_TYPES_PR, LOAN_TRANCHE_INFO, LOAN_STOP_RATIO_INFO, LOAN_TRANCHE_PAYMENT_PLAN, GLBL_TARIH, TRN_BROKER, LOAN_API, LOAN_REPORT_API; [calculate_date](#calculate-date), [table_log_operation](#table-log-operation), [create_tranche_history](#create-tranche-history). See [Dependency register](dependencies.md).

**Errors:** Multiple eligible main tranches, WOFF status or negative charge invokes R; per-loan handler adds document context. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-interest-and-penalties)

<a id="get-pen-info-for-calc"></a>
#### get_pen_info_for_calc

**Type:** Procedure

**Description**

Returns overdue-principal exposure for the specified tranche and overdue age for the overall loan. The two outputs intentionally have different selection scopes in the active query.

##### 1. Eligible rows

Join LOAN_TRANCHE_PAYMENT_PLAN to LOAN_ACC_TYPES_PR by account type. Require exact P_DOC_NO, HAS_PAYMENT_PLAN_YN = Y, IS_CLOSED = N, and account group OVD_MAIN or OVD_INT. The outer WHERE has no active tranche-number predicate and no plan-date cutoff.

##### 2. Exposure and age formulas

The aggregate exposure is SUM of NVL(PAYMENT_AMOUNT,0) - NVL(PAID_AMOUNT,0) only for rows matching P_TRANCHE_NO, OVD_MAIN and PLAN_DATE <= P_DATE. Other selected rows contribute zero. Overdue age is P_DATE - MIN(PLAN_DATE) across all selected open overdue groups and all tranches in the document, including future and zero-amount rows. This is Oracle date subtraction, not a business-day count or an amount-weighted age.

For example, as of 10 December, assume tranche 1 has overdue principal 120 on 5 December and tranche 2 has open overdue interest dated 1 December. Requesting tranche 1 returns 120 and nine days (assuming midnight dates). The age is not restricted to tranche 1. A NULL tranche selector does not wildcard the exposure CASE.

##### 3. Validation and output

If either aggregate amount or age is negative, invoke R. Return NVL(amount,0) and NVL(age,0) via OUT parameters. With no rows, both aggregates are NULL and both outputs become zero. If all selected dates are future, age can be negative and invoke R. No direct DML, COMMIT, ROLLBACK or local exception handler.

**Source reference:** current Body lines 1743–1776; Specification lines 101–105.

**Signature**

```sql
procedure get_pen_info_for_calc(p_date                   in date default glbl.getsysdate,
                                  p_doc_no                 in varchar2,
                                  p_tranche_no             in number,
                                  p_ovd_amount             out number,
                                  p_calculated_pen_day_cnt out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Reference date for due principal cutoff and loan-wide age subtraction |
| `p_doc_no` | IN | Exact loan document |
| `p_tranche_no` | IN | Exact tranche for overdue-principal exposure only; does not limit age |
| `p_ovd_amount` | OUT | OUT aggregate due OVD_MAIN exposure for specified tranche, NULL normalized to zero |
| `p_calculated_pen_day_cnt` | OUT | OUT age from earliest open OVD_MAIN/OVD_INT date across loan, NULL normalized to zero |

**Dependencies:** LOAN_TRANCHE_PAYMENT_PLAN, LOAN_ACC_TYPES_PR, R. See [Dependency register](dependencies.md).

**Errors:** Negative aggregate exposure or overdue age invokes R; SQL errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-interest-and-penalties)

---

<a id="domain-overdue-and-transit"></a>
## Overdue and transit

Classifies overdue positions and applies overdue/transit corrections.

<a id="get-ovd-trs-oper-type"></a>
#### get_ovd_trs_oper_type

**Type:** Function

**Description**

Classifies a tranche-related outstanding amount as OVERDUE, TRANSIT or no operation. The function evaluates supplied balances, maturity, grace-period configuration and account group; it does not move balances or update the plan.

##### 1. Balance validation

Reject NVL(P_OVD_BALANCE,0) < 0 and P_BALANCE < 0 through R. A NULL overdue balance is treated as zero for these validation and configuration branches, but the later classification uses the original P_BALANCE + P_OVD_BALANCE expression. A NULL operand can therefore prevent amount-dependent predicates from matching.

##### 2. Effective threshold and period

Initialize the threshold from P_OVERDUE_MIN_AMOUNT and period type from P_OVERDUE_TYPE. Apply the following priority:

| Condition | Effective threshold | Effective period type |
|---|---|---|
| Loan status WOFF | 0 | TO_CHAR(P_PYMT_DAY) |
| At/after maturity, no existing overdue balance | 0 | Original configured type |
| At/after maturity, positive overdue balance | 0 | TO_CHAR(P_PYMT_DAY) |
| Positive overdue balance before maturity | Original threshold | TO_CHAR(P_PYMT_DAY) |
| Otherwise | Original threshold | Original configured type |

The maturity comparison is inclusive. Existing overdue balance switches the date rule to the payment-day type, while maturity removes the amount threshold.

##### 3. Calculate transition date

Call [calculate_date](#calculate-date) with the effective period type, P_PLAN_DATE as transaction date, supplied grace end, loan maturity, payment day and P_CONFIGURE_DATE = NONE. The resulting date is used for the comparison against P_DATE. The exact working-date rules belong to that helper; the classifier does not independently add a fixed number of grace days.

##### 4. Classification priority

Let D be the calculated date, B = P_BALANCE + P_OVD_BALANCE, and T the effective threshold.

| Priority | Condition | Result |
|---:|---|---|
| 1 | OVD_MAIN group, penalty-on-interest Y, loan maturity strictly after processing date | NULL |
| 2 | Group is neither OVD_MAIN nor OVD_INT, D <= processing date, B > T | OVERDUE |
| 3 | Eligible transit group and either D > processing date or B BETWEEN 0.01 AND T | TRANSIT |
| Otherwise | No preceding match | NULL |

For priority 3, eligible means either grace-in-transit Y and group not in MAIN_TRS/INT_TRS, or grace-in-transit N and group not in MAIN/INT. These are exclusion lists, not positive account-group whitelists. No explicit check rejects other flag values. The CASE chooses its first matching condition.

##### 5. Illustrative scenarios

Assume MAIN, no earlier overdue amount, effective threshold 20 and an effective calculated date on or before the processing date. An outstanding amount of 25 yields OVERDUE. An amount of 20 does not exceed the threshold; it can yield TRANSIT when grace-in-transit is Y. With a future effective date, the transit branch can match without a positive balance test, provided the account-group condition matches and no preceding branch applies.

These examples fix the result of CALCULATE_DATE for illustration and are not executed Oracle tests.

##### 6. Effects and error boundary

Returns the operation code or NULL. No direct DML, journal operation, COMMIT or ROLLBACK occurs. The caller prepares a queue and performs any later posting. Negative balances invoke R; errors from the delegated date calculation propagate without a local handler.

**Source reference:** supplied current LOAN_TRANCHE_API Body lines 13–104; Specification lines 33–46.

**Signature**

```sql
function get_ovd_trs_oper_type(p_date               in date,
                                 p_acc_type_group     in varchar2,
                                 p_plan_date          in date,
                                 p_balance            in number,
                                 p_overdue_min_amount in number,
                                 p_ovd_balance        in number,
                                 p_loan_end_date      in date,
                                 p_grace_end_date     in date,
                                 p_pymt_day           in number,
                                 p_overdue_type       in varchar2,
                                 p_loan_status        in varchar2,
                                 p_is_pen_calc_on_int in varchar2, 
                                 p_is_grace_applied_in_trs_acc in varchar2)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Processing date compared against maturity and calculated transition date |
| `p_acc_type_group` | IN | Account group used in priority-ordered overdue and transit predicates |
| `p_plan_date` | IN | Scheduled installment date passed as transaction date to CALCULATE_DATE |
| `p_balance` | IN | Current outstanding amount; negative values invoke R |
| `p_overdue_min_amount` | IN | Initial overdue threshold, overridden to zero for WOFF or matured loans |
| `p_ovd_balance` | IN | Existing overdue amount; positive balance switches period rule; negative values invoke R |
| `p_loan_end_date` | IN | Maturity; inclusive boundary for threshold reset |
| `p_grace_end_date` | IN | Grace end date forwarded to date helper |
| `p_pymt_day` | IN | Payment-day period type used in WOFF/existing-overdue branches |
| `p_overdue_type` | IN | Original configured period type |
| `p_loan_status` | IN | Loan status; WOFF overrides threshold and period |
| `p_is_pen_calc_on_int` | IN | Y suppresses OVD_MAIN classification before maturity |
| `p_is_grace_applied_in_trs_acc` | IN | Y/N determines transit account-group eligibility |

**Returns:** VARCHAR2: OVERDUE, TRANSIT or NULL.

**Dependencies:** [calculate_date](#calculate-date), LOAN_OVERDUE_TRANSIT_QUEUE and LOAN_TRANCHE_PERIODS column types, R. See [Dependency register](dependencies.md).

**Errors:** Negative current or overdue balance invokes R; delegated date-calculation errors may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdue-and-transit)

<a id="do-overdue-transit-operation"></a>
#### do_overdue_transit_operation

**Type:** Procedure

**Description**

Processes tranche overdue/transit transitions in two layers: loan-level accounting and tranche-level plan/balance updates. It prepares a queue first, then processes each selected loan/operation group.

##### 1. Build and commit transition queue

Call private PREPARE_LOANS_FOR_OVD_TRS for MAIN and INT, passing date, branch bounds, document and optional tranche. The helper deletes queue rows by document, plan type and branch range (not tranche), then selects open, nonzero outstanding, plan-enabled tranche installments with PLAN_DATE <= P_DATE, belonging to active tranche-enabled loans not exempted by EOD_PROGRAMS_EXCEPTION with NVL(OPER_TABLE,'LO') = LO. MAIN includes MAIN/MAIN_TRS/OVD_MAIN groups; INT includes INT/INT_TRS/OVD_INT. The helper calculates regular/transit and overdue exposure via document-partitioned windows, not separate tranche totals, and derives PLAN_DATE_MAX for non-overdue groups. It uses the tranche's grace end and date rule, contract/product thresholds and flags, and calls GET_OVD_TRS_OPER_TYPE. Only classified rows are inserted. The public method commits after both preparations, before processing any groups.

##### 2. Group operations and prepare snapshots

Iterate distinct document, operation, loan status, product, maturity, branch, offer and grace-in-transit flag from the queue, applying document and branch filters. The public group cursor does not reapply a tranche filter. Clear LOAN_API metadata, remove previous batch errors for the selected operation/document, clear journal collection and local tranche movement record. Reject missing product code and allocate FID. Snapshot both tranche info and tranche payment plan for every distinct queued tranche of the document/operation.

Check for OVD_MAIN when operation is OVERDUE, or MAIN_TRS when TRANSIT, in CS_ACCOUNT. If none exist, call LOAN_API.CREATE_ACCOUNT with document, operation and FID. This is a representative account check, not verification of every mapped account.

##### 3. Build loan-level journal and update installments

Aggregate queue plan amounts by document, operation and account type. Join LOAN_OVERDUE_MAPPING filtered by grace-in-transit flag and map its source/destination account types from NORM to current status. Resolve source/destination CS_ACCOUNT through outer joins. For each positive aggregate, append a journal pair: debit destination, credit source, equal amount. Missing joined account coordinates are not explicitly checked at this point.

For matching open plan rows (document, tranche, account type, plan date, operation, due by P_DATE), close the source row by FID with PAYMENT_AMOUNT = NVL(PAID_AMOUNT,0). Add its original outstanding amount to the same document/tranche/date/destination type, setting IS_CLOSED = N and the corresponding overdue or transit date to P_DATE (other date NULL). Insert a destination row when none was updated, with zero paid, preserved remaining amount and schedule-update type. The insert does not explicitly preserve the grace flag. The plan loop runs even for a nonpositive journal aggregate.

Example: source scheduled 200 and paid 50 transfers outstanding 150. The source remains closed at 50; a destination with scheduled amount 40 becomes 190. This example assumes one matching source/destination row.

##### 4. Supplementary calculated transit interest

For OVERDUE, derive the amount by summing distinct TRS_CALC_INT_AMOUNT per queued tranche, then summing across tranches. Find literal TRS_CALC_INT and OVD_CALC_INT account rows with a matching status-mapped configuration and grace flag. When the sum is nonzero, add a debit to OVD_CALC_INT and credit to TRS_CALC_INT for that amount. The additional mapping query does not explicitly restrict its operation code. This amount is derived from the queue, not independently refreshed from the account balance.

##### 5. Posting and loan history

Resolve caller by operation, call LOAN_API.DO_JOURNAL_ENTRY in POST/EOD mode, finalize additional information and create I-mode loan history with EOD_SOD = E, using the allocated FID and P_DATE. The wrapper does not explicitly assert that each queued amount produced a journal pair.

##### 6. Tranche movement reconstruction

Group queued rows per document, tranche and operation, map each account type back to NORM, and sum amounts for MAIN, INT, MAIN_TRS, INT_TRS, OVD_MAIN and OVD_INT. Let M,I,MT,IT,OM,OI denote these sums and C the distinct summed calculated transit interest. The active assignments are:

| Operation and flag | MAIN / INT deltas | MAIN_TRS / INT_TRS deltas | OVD_MAIN / OVD_INT deltas | OVD_CALC_INT / TRS_CALC_INT deltas |
|---|---|---|---|---|
| TRANSIT, Y | -M / -I | M+OM / I+OI | -OM / -OI | 0 / 0 |
| TRANSIT, other | M+OM / I+OI | Not reassigned | -OM / -OI | Not reassigned |
| OVERDUE, Y | -M / -I | -MT / -IT | M+MT / I+IT | C / -C |
| OVERDUE, other | -M / -I | Not reassigned | M+MT / I+IT | Not reassigned |

The record is cleared at group start, not within the per-tranche loop. A non-reassigned field is not necessarily freshly zero; CREATE_TRANCHE_HISTORY normalizes NULL input deltas to zero for its balance update. Its I-mode insert receives the raw assigned values. The history call uses zero penalty and virtual-interest deltas. These are literal assignments, not a corrected or generalized transition formula.

##### 7. Follow-up correction, control and transactions

If loan maturity > P_DATE, call OVD_AMOUNT_CORRECTION with the current FID as caller. This may further reconcile overdue principal against overdue interest. Then invoke tranche DO_PLAN_CONTROL using its default date. Commit each group. On group exception, rollback, log the batch error with FID, P_DATE, operation, P_MIN_ID and document. FID is not reset before every early group action. Finally call HAS_BATCH_ERROR for OVERDUE and TRANSIT separately. Preparation and previous successful groups remain committed; the exact reporting behavior of the external utility is not established here.

**Source reference:** current Body lines 1300–1741; private queue helper lines 105–251; Specification lines 95–99.

**Signature**

```sql
Procedure do_overdue_transit_operation(p_min_id     number default null,
                                         p_max_id     number default null,
                                         p_doc_no     in varchar2 default null,
                                         p_tranche_no in number default null,
                                         p_date       in date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_min_id` | IN | Inclusive lower branch bound; NULL becomes 0; used in batch error calls |
| `p_max_id` | IN | Inclusive upper branch bound; NULL becomes 999999 |
| `p_doc_no` | IN | Optional document filter for preparation, group selection and final error checks |
| `p_tranche_no` | IN | Optional tranche filter for queue insertion; not reapplied by outer group cursor |
| `p_date` | IN | Transition date, due cutoff and history date; final plan control uses its own default |

**Dependencies:** LOAN_TRANCHE_OVERDUE_TRANSIT_QUEUE, LOAN_OVERDUE_MAPPING, LOAN_TRANCHE_PAYMENT_PLAN, LOAN_TRANCHE_INFO, KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, CS_ACCOUNT, EOD_PROGRAMS_EXCEPTION, TRN_BROKER, LOAN_API, GNI_UTILITY; [get_ovd_trs_oper_type](#get-ovd-trs-oper-type), [table_log_operation](#table-log-operation), [create_tranche_history](#create-tranche-history), [ovd_amount_correction](#ovd-amount-correction). See [Dependency register](dependencies.md).

**Errors:** Missing product or delegated failure is handled within the group by rollback and batch logging; queue preparation/final utility failures are outside that handler. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdue-and-transit)

<a id="ovd-amount-correction"></a>
#### ovd_amount_correction

**Type:** Procedure

**Description**

Reconciles overdue principal with overdue interest and, when pending schedule conversion is enabled, a calculated principal-installment cap. It moves signed principal amounts between regular and overdue buckets, updates the tranche plan, and posts the corresponding loan-level accounting operation.

##### 1. Candidate selection

Resolve the caller for OVD_AMOUNT_CORRECTION during local initialization. Select active KRD_TEKLIF_DETAY contracts joined to PKRD_TURKOD_PR by product code. Require KDATE IS NULL, IS_PEN_CALC_ON_INT = Y, WITH_TRANCHE_INFO_YN = Y and BITME_TAR >= P_DATE. P_DOC_NO is an optional selector using equality to NVL.

Within each loan select LOAN_TRANCHE_INFO rows where TRANCHE_NO = MAIN_TRANCHE_NO, excluding rows for which OVD_MAIN_AMOUNT < OVD_INT_AMOUNT and MAIN_AMOUNT = 0. The NOT condition does not normalize NULL operands. Reject more than one selected main tranche through R. The effective interest rate is NVL(tranche INT_RATIO, contract FAIZ_ORAN), overridden to zero when PLAN_INT_POSTING_TYPE = ON_DUE_DAY.

##### 2. Resolve pending conversion and principal cap

For HAS_SCHEDULE_CONVERSION = Y, require exactly one PKRD_ODETIP_PR record for the product FID with HAS_SCHEDULE_CONVERSION = Y and SCHEDULE_CONVERSION_TYPE = PENDING. Load its corresponding LOAN_SCHEDULE_TYPES row. Missing or ambiguous configuration invokes R.

When conversion is enabled and MAIN_AMOUNT + OVD_MAIN_AMOUNT > 0, obtain the latest plan date for the main tranche. Determine the next payment date through CALCULATE_DATE(NEXT_PYMT_DATE, ADD_MONTHS(contract conversion date,1), NULL, tranche maturity, payment day). Call LOAN_API.CREATE_SCHEDULE with the latest plan date as begin date, the derived payment date for both principal and interest, total principal (regular plus overdue), the effective rate, tranche convention, configured grace/periods and stop intervals returned by LOAN_API.GET_STOP_RATIO_INFO. The first principal installment in ODEME_PLAN_TMP becomes the overdue principal cap; the scalar lookup requires a unique first-date row.

Otherwise the cap is the current overdue interest amount. No separate positive-cap normalization is applied.

##### 3. Signed principal correction

Calculate target = LEAST(OVD_INT_AMOUNT, calculated cap), difference = OVD_MAIN_AMOUNT - target.

| Difference | Correction C |
|---|---|
| Negative | LEAST(MAIN_AMOUNT, ABS(difference)) |
| Positive | -difference |
| Zero | 0 |

The new regular principal is MAIN_AMOUNT - C; new overdue principal is OVD_MAIN_AMOUNT + C. A positive C moves regular principal into overdue; a negative C reverses that direction. The positive transfer cannot exceed the selected regular principal, but the code does not independently normalize all operands.

For example, regular principal 500, overdue principal 40 and target 100 give C = 60, resulting in 440 regular and 100 overdue. If overdue principal is 140 with target 100, C = -40, returning 40 to regular principal. These are illustrative calculations, not database execution results.

##### 4. Snapshot and tranche history

Allocate a transaction FID for the loan, snapshot LOAN_TRANCHE_INFO and LOAN_TRANCHE_PAYMENT_PLAN using TABLE_LOG_OPERATION in LOGGING mode, then call CREATE_TRANCHE_HISTORY with I, principal delta -C and overdue-principal delta C. These steps run even when C is zero. The history procedure applies the signed changes to the stored tranche balances and closes relevant interest residuals on nonzero principal changes.

Resolve the MAIN, OVD_MAIN and OVD_INT account types through LOAN_API.GET_ACC_TYPE_BY_STATUS, from NORM to current status.

##### 5. Reconcile scheduled amounts

Update the latest MAIN plan date to scheduled amount = NVL(paid,0) + new regular principal; set IS_CLOSED to N when that resulting amount is positive, otherwise Y. Close earlier OVD_MAIN rows without a corresponding same-date positive outstanding OVD_INT row by reducing their scheduled amount to paid.

If the new overdue principal is positive, iterate open OVD_INT rows in ascending plan date. Allocate the lesser of the outstanding interest row and remaining overdue principal to its same-date OVD_MAIN row, plus any already paid principal. Insert a corresponding OVD_MAIN row when none exists, resetting paid amount, overdue date and transit date as shown in the body. The loop's remaining amount is reduced by the cursor record's outstanding amount; in the insertion branch that record has already been modified to the allocated amount. Close later OVD_MAIN rows after the last processed date. A positive undistributed remainder invokes R.

Several plan updates use the original P_DOC_NO parameter rather than the selected loan document, while other predicates use tranche number alone. Explicit NULL document input can select multiple contracts but does not make those equality-based updates match their rows. The last-plan-date variable is not explicitly reset for each candidate. These are source-observed scope differences, not tested production defects.

##### 6. Accounting and loan history

Only when C is nonzero, join CS_ACCOUNT for the mapped regular and overdue principal accounts by loan document. For positive C, debit OVD_MAIN and credit MAIN; for negative C, debit MAIN and credit OVD_MAIN with ABS(C). If entries exist, call LOAN_API.DO_JOURNAL_ENTRY with POST and EOD flag Y, then LOAN_API.CREATE_LOAN_HISTORY in I mode for OVD_AMOUNT_CORRECTION, including CALLER_TX_FID in additional information. The original caller FID links the correction to the originating operation.

The tranche history and snapshot happen before the nonzero accounting gate. No explicit assertion requires a journal pair to exist. Finally call DO_PLAN_CONTROL for the selected document, using its default logical date rather than P_DATE.

##### 7. Transaction scope

No explicit COMMIT, ROLLBACK or outer exception handler. Schedule generation has its own autonomous log, while snapshot, tranche updates and loan accounting are coordinated through delegates. The caller must establish transaction consistency. The procedure does not establish that all delegated posting requests succeed.

**Source reference:** supplied current LOAN_TRANCHE_API Body lines 312–703; Specification lines 48–50.

**Signature**

```sql
procedure ovd_amount_correction(p_date          in date,
                                  p_doc_no        in varchar2,
                                  p_caller_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_date` | IN | Reference date for maturity eligibility and correction history; final plan control uses its default date |
| `p_doc_no` | IN | Optional initial loan selector; some later plan updates use exact equality to this input |
| `p_caller_tx_fid` | IN | Original transaction FID stored as CALLER_TX_FID in loan-level history |

**Dependencies:** KRD_TEKLIF_DETAY, PKRD_TURKOD_PR, PKRD_ODETIP_PR, LOAN_SCHEDULE_TYPES, LOAN_TRANCHE_INFO, LOAN_TRANCHE_PAYMENT_PLAN, ODEME_PLAN_TMP, CS_ACCOUNT, TRN_BROKER, LOAN_API; [calculate_date](#calculate-date), [create_tranche_history](#create-tranche-history), [table_log_operation](#table-log-operation), [do_plan_control](#do-plan-control). See [Dependency register](dependencies.md).

**Errors:** Missing/duplicate conversion configuration, multiple selected main tranches or an unallocated overdue-principal remainder invokes R; delegated errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdue-and-transit)

---

<a id="domain-dates-and-loan-lookup"></a>
## Dates and loan lookup

Retrieves loans and calculates processing, payment, and overdue dates.

<a id="get-loan-info"></a>
#### get_loan_info

**Type:** Function

**Description**

Returns the complete contract record for a tranche-enabled loan. This is a lookup and eligibility gate, not a balance calculator or package-cache initializer by itself.

##### 1. Contract selection

SELECT * INTO a local KRD_TEKLIF_DETAY%ROWTYPE using SENED_NO = P_DOC_NO and WITH_TRANCHE_INFO_YN = Y. Exactly one row must match. The tranche-enable flag is an exact equality: NULL, N and any other value do not qualify.

No KDATE, loan status, product, branch or balance filter is applied. An already closed loan with the tranche flag Y can therefore still be returned by this accessor. Explicit NULL document input does not act as a wildcard.

##### 2. Return value and failure handling

Return the local record unchanged, including the contract's configured rates, status, combination number and dates. The inner WHEN OTHERS catches lookup failures (including missing and duplicate records) and calls RAISE_APPLICATION_ERROR with code -20007 and GNI_MESSAGE.GET_MESSAGE('GNI_SYSTEM_KREDIT_TABLE_SEHV'). The original SQLERRM is not appended by the wrapper.

A tranche-enabled document that resolves uniquely returns its contract row. The same document with flag N reaches the error handler. The localized error text depends on message configuration.

##### 3. State and dependencies

The function itself does not assign G_LOAN_INFO; callers such as CREATE_TRANCHE explicitly assign the returned row to that global. It does not load the schedule header. The separate private GET_LOAN_SCHE_INFO (Body lines 2677–2692) selects KRD_ODEME_PLAN by SENED_NO and uses the same error code/message key. Neither accessor performs DML or explicit COMMIT/ROLLBACK.

**Source reference:** current LOAN_TRANCHE_API Body lines 2659–2675; Specification lines 114–115.

**Signature**

```sql
function get_loan_info(p_doc_no in varchar2)
    return krd_teklif_detay%rowtype;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Exact document identifier; only contracts with WITH_TRANCHE_INFO_YN = Y qualify |

**Returns:** KRD_TEKLIF_DETAY%ROWTYPE: complete matching tranche-enabled contract record.

**Dependencies:** KRD_TEKLIF_DETAY, GNI_MESSAGE.GET_MESSAGE. See [Dependency register](dependencies.md).

**Errors:** Lookup failures invoke RAISE_APPLICATION_ERROR(-20007) with configured GNI_SYSTEM_KREDIT_TABLE_SEHV message. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-dates-and-loan-lookup)

<a id="calculate-date"></a>
#### calculate_date

**Type:** Function

**Description**

Calculates a date by applying a sequence of period tokens, optional configured dynamic rules, payment-day alignment and maturity constraints. It is used by tranche scheduling and overdue/transit classification.

##### 1. Initialize and validate configuration mode

Initialize working date from P_TRN_DATE and working grace end from P_GRACE_END_DATE. Supported non-NULL modes are PYMT_DATE, LOAN_END_DATE, END_DATE and NONE. Invalid non-NULL input invokes R; NULL is not explicitly rejected by NOT IN. The error message omits LOAN_END_DATE even though that value is accepted.

##### 2. Period token evaluation

Iterate IN_LIST(P_PERIOD_TYPE). Each token may end with a vertical-bar character, which is removed and disables payment-day alignment for that token. Apply the following case-sensitive rules:

| Token | Calculation |
|---|---|
| Y followed by digits | ADD_MONTHS(working date, years × 12) |
| M followed by digits | ADD_MONTHS(working date, months) |
| D followed by digits | Working date plus indicated days |
| Digits only | Advance one day at a time until day-of-month equals token |
| Other | Load one LOAN_TRANCHE_PERIODS record by PERIOD_TYPE; execute its RESULT_FUNCTION dynamically |

The configured dynamic block receives four IN binds (working date, payment day, working grace end and loan maturity) and one OUT bind (result date). It can implement rules not inferable from the package alone, such as configured NEXT_PYMT_DATE. Missing or duplicate configuration or dynamic execution failure invokes R.

##### 3. Apply date mode after each token

| P_CONFIGURE_DATE | Payment-day alignment | Maturity cap |
|---|---|---|
| PYMT_DATE | Yes, when enabled | No |
| END_DATE | Yes, when enabled | LEAST(result, maturity) |
| LOAN_END_DATE | No | LEAST(result, maturity) |
| NONE | No | No |

Payment-day alignment requires NVL(L_EXC.CHECK_PYMT,Y) = Y and no trailing-bar opt-out; it advances the result day by day until the requested day-of-month is reached. The local rule record L_EXC is loaded only for configured tokens and is not cleared for subsequent built-in tokens, so a prior configured CHECK_PYMT may affect their alignment.

After each token assign its result to both working date and working grace end. The sequence is taken from IN_LIST; the cursor does not specify ORDER BY.

For example, with a starting date of 10 January, token D5 and payment day 20, NONE returns 15 January, whereas PYMT_DATE aligns to 20 January when alignment is enabled. With maturity 18 January, END_DATE caps that aligned result at 18 January.

##### 4. Final END_DATE adjustment

If mode is END_DATE, returned day differs from P_PYMT_DAY, the original token string contains the exact comma-delimited END_DATE token, and result is later than P_TRN_DATE, adjust again. If its day exceeds the payment day, return month start + payment day - 1; otherwise use GREATEST(previous month start + payment day - 1, P_TRN_DATE). The source does not reapply the maturity cap afterward.

##### 5. Input assumptions and output

Return the final result date; an empty token result can leave it NULL. The numeric-token and payment-day loops have no explicit validation of the 1–31 range or termination guard, and valid days such as 31 can move into a later month. The algorithm does not independently apply a holiday calendar. No direct DML, COMMIT or ROLLBACK; dynamic-rule effects are outside the supplied implementation. Examples are illustrative, not runtime tests.

**Source reference:** supplied current Body lines 2866–2969; Specification lines 125–131.

**Signature**

```sql
function calculate_date(p_period_type    varchar2,
                          p_trn_date       date,
                          p_grace_end_date date,
                          p_loan_end_date  date,
                          p_pymt_day       number,
                          p_configure_date varchar2 default 'PYMT_DATE')
    return date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_period_type` | IN | Period token sequence; built-in Y/M/D/numeric tokens or configured rule; trailing vertical bar disables alignment |
| `p_trn_date` | IN | Initial working date |
| `p_grace_end_date` | IN | Initial grace end; replaced by each token result |
| `p_loan_end_date` | IN | Maturity forwarded to configured rule and used by capped modes |
| `p_pymt_day` | IN | Day-of-month used by optional forward alignment |
| `p_configure_date` | IN | PYMT_DATE, LOAN_END_DATE, END_DATE or NONE; defaults to PYMT_DATE |

**Returns:** DATE calculated from the token sequence and configured adjustment mode.

**Dependencies:** LOAN_TRANCHE_PERIODS, IN_LIST, configured RESULT_FUNCTION dynamic SQL. See [Dependency register](dependencies.md).

**Errors:** Invalid non-NULL mode, configured rule lookup or dynamic execution failure invokes R; invalid dates or day values can fail or prolong loops. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-dates-and-loan-lookup)

<a id="get-ovd-date"></a>
#### get_ovd_date

**Type:** Function

**Description**

Looks up the loan's maturity date and product-level overdue minimum amounts in `KRD_TEKLIF_DETAY` and `PKRD_TURKOD_PR`. It chooses the principal or interest threshold from `p_acc_type`, then examines open, nonzero overdue payment-plan amounts joined to tranche configuration and account groups `OVD_MAIN`/`OVD_INT` through the requested date. Each plan date is transformed using `calculate_date` with the tranche overdue-period settings. The query uses a cumulative window sum to identify the applicable earliest overdue date relative to the threshold, rather than merely returning the minimum raw payment-plan date.

**Signature**

```sql
Function get_ovd_date(p_doc_no   varchar2,
                        p_acc_type varchar2,
                        p_date     date default glbl.getsysdate) return date;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_acc_type` | IN | Account type filter or target account classification. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 5626–5711.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-dates-and-loan-lookup)

<a id="get-pym-startdate"></a>
#### get_Pym_Startdate

**Type:** Function

**Description**

Finds first or next repayment date for tranche. Uses plan end/current dates, payment day/frequency, account group, loan maturity and optional closed-plan check to determine the payment start date.

**Signature**

```sql
Function get_Pym_Startdate(p_Doc_No          In Varchar2,
                             p_tranche_no      In number,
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
| `p_Doc_No` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_pymt_date` | IN | Reference payment date used to calculate the next payment start date. |
| `p_pymt_day` | IN | Configured payment day. |
| `p_pymt_period` | IN | Payment periodicity used for the next repayment date. |
| `p_acc_type` | IN | Account type filter or target account classification. |
| `p_loan_end_Date` | IN | Loan maturity date. |
| `p_check_is_closed` | IN | Whether closed payment-plan rows are considered (default Y). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 5711–5815.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-dates-and-loan-lookup)

---

<a id="domain-history-and-reversal"></a>
## History and reversal

Records tranche movements and restores transaction-related state.

<a id="create-tranche-history"></a>
#### create_tranche_history

**Type:** Procedure

**Description**

Maintains tranche-level operation history and signed balance changes. Unlike loan-level history reconstructed from posted journal lines, this procedure receives its monetary movements directly from its caller.

##### 1. History mode

| P_TRN_TYPE | History effect |
|---|---|
| I or U | INSERT one LOAN_TRANCHE_OPERATION_HISTORY row with supplied amounts, date, FID, operation, document, tranche and EOD/SOD marker |
| D | DELETE rows matching TX_FID and TRANCHE_NO |
| Other or NULL | Enters the same DELETE branch initially; later mode validation invokes R |

Both I and U insert; U is not a history-row UPDATE. The deletion predicate does not include document, operation or date. FID is inserted as NULL, with identifier generation dependent on target schema. The GLBL_TRANSACTION validation block is commented out. P_LP_MAIN_AMOUNT is declared but not written by the active INSERT or balance UPDATE. P_PEN_MAIN_AMOUNT_REAL is written to history only.

##### 2. Apply signed balance changes

For all modes, update LOAN_TRANCHE_INFO by TRANCHE_NO alone. For each of the ten balance fields listed below, new balance = NVL(existing balance,0) + NVL(input delta,0).

| Input delta | Tranche balance column |
|---|---|
| P_MAIN_AMOUNT | MAIN_AMOUNT |
| P_MAIN_TRS_AMOUNT | MAIN_TRS_AMOUNT |
| P_INT_AMOUNT | INT_AMOUNT |
| P_INT_TRS_AMOUNT | INT_TRS_AMOUNT |
| P_OVD_MAIN_AMOUNT | OVD_MAIN_AMOUNT |
| P_OVD_INT_AMOUNT | OVD_INT_AMOUNT |
| P_OVD_CALC_INT_AMOUNT | OVD_CALC_INT_AMOUNT |
| P_TRS_CALC_INT_AMOUNT | TRS_CALC_INT_AMOUNT |
| P_PEN_MAIN_AMOUNT | PEN_MAIN_AMOUNT |
| P_INT_VIRT_AMOUNT | INT_VIRT_AMOUNT |

Return DOC_NO into a local variable, and invoke R when no row was updated. There is no explicit comparison of that returned document to P_DOC_NO, no independent nonnegative-balance check, and no automatic inversion of the input delta on D.

For example, a regular principal balance of 500 with delta -60 and overdue principal 40 with delta +60 becomes 440 and 100. A caller reversing that change must supply +60 and -60 respectively; merely changing mode to D does not invert the arithmetic.

##### 3. Calculation-access date

Leave a NULL LAST_CALC_ACCESS_DATE as NULL. When it was non-NULL and P_NULL_CALC_ACCESS = Y, set it to GLBL.GETSYSDATE - 1. Otherwise preserve the existing date. The flag does not literally set a non-NULL date to NULL, nor does the change use P_TRN_DATE as its reference.

##### 4. Interest residual lifecycle

For modes I and U, invoke LOAN_API.LOAN_INT_DIFF_OPERATION with CLOSE whenever the relevant signed principal delta is nonzero. For D, use OPEN under the same delta conditions.

| Nonzero delta | Source account | Residual account(s) |
|---|---|---|
| MAIN | MAIN | INT |
| MAIN_TRS | MAIN_TRS | TRS_CALC_INT |
| OVD_MAIN | OVD_MAIN | OVD_CALC_INT, PEN_MAIN |

Pass the tranche number as the delegated P_DOC_NO, the supplied transaction/date/operation, EOD/SOD defaulted to D, NULL payment date, zero plan/current interest, and original amount zero for CLOSE or NULL for OPEN. The output calculation amount is not used further. The residual delegate's OPEN predicate is based on CLOSE_TX_FID; see its own documented scope rather than assuming these account arguments restrict every reopened row.

##### 5. Validation ordering and transaction effects

Unsupported modes reach R only after the history deletion and tranche balance update statements. The procedure has no explicit COMMIT, ROLLBACK or local exception handler. Callers must supply correct signed movements, valid mode, consistent identifiers and rollback handling. The history/balance updates are not an independently verified journal reconciliation.

**Source reference:** supplied current Body lines 704–967; Specification lines 58–77.

**Signature**

```sql
procedure create_tranche_history(p_trn_date             in date,
                                   p_tx_fid               in number,
                                   p_oper_type            in varchar2,
                                   p_doc_no               in varchar2,
                                   p_tranche_no           in number,
                                   p_trn_type             in varchar2,
                                   p_eod_sod              in varchar2 default null,
                                   p_main_amount          in number default 0,
                                   p_main_trs_amount      in number default 0,
                                   p_int_amount           in number default 0,
                                   p_int_trs_amount       in number default 0,
                                   p_ovd_main_amount      in number default 0,
                                   p_ovd_int_amount       in number default 0,
                                   p_ovd_calc_int_amount  in number default 0,
                                   p_trs_calc_int_amount  in number default 0,
                                   p_pen_main_amount      in number default 0,
                                   p_int_virt_amount      in number default 0,
                                   p_LP_MAIN_AMOUNT       in number default 0,
                                   p_pen_main_amount_real in number default 0,
                                   p_null_calc_access     in varchar2 default 'N');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_trn_date` | IN | Operation transaction date. |
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |
| `p_oper_type` | IN | Operation category or operation identifier. |
| `p_doc_no` | IN | Document stored in inserted history; balance UPDATE is keyed by tranche number alone |
| `p_tranche_no` | IN | Tranche identifier used in deletion, balance UPDATE and residual calls |
| `p_trn_type` | IN | I/U insert history; D deletes history; all modes apply supplied signed deltas before final mode validation |
| `p_eod_sod` | IN | History processing marker; residual delegate defaults NULL to D |
| `p_main_amount` | IN | Signed change to regular principal balance. |
| `p_main_trs_amount` | IN | Signed change to principal in transit. |
| `p_int_amount` | IN | Signed change to regular interest balance. |
| `p_int_trs_amount` | IN | Signed change to interest in transit. |
| `p_ovd_main_amount` | IN | Signed change to overdue principal. |
| `p_ovd_int_amount` | IN | Signed change to overdue interest. |
| `p_ovd_calc_int_amount` | IN | Signed change to accrued overdue interest. |
| `p_trs_calc_int_amount` | IN | Signed change to accrued transit interest. |
| `p_pen_main_amount` | IN | Signed change to principal penalty balance. |
| `p_int_virt_amount` | IN | Signed change to virtual interest amount. |
| `p_LP_MAIN_AMOUNT` | IN | Legacy LP principal amount argument; not written to the shown history INSERT or tranche balance UPDATE. |
| `p_pen_main_amount_real` | IN | Actual penalty amount recorded in operation history; not added to the shown tranche balance UPDATE. |
| `p_null_calc_access` | IN | Y shifts an existing non-NULL access date to logical business date minus one |

**Dependencies:** LOAN_TRANCHE_OPERATION_HISTORY, LOAN_TRANCHE_INFO, GLBL.GETSYSDATE, [LOAN_API.loan_int_diff_operation](../loan-api/api-reference.md#loan-int-diff-operation). See [Dependency register](dependencies.md).

**Errors:** No matching tranche UPDATE or unsupported mode invokes R; direct DML and residual delegate errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-history-and-reversal)

<a id="table-log-operation"></a>
#### table_log_operation

**Type:** Procedure

**Description**

Captures and restores transaction-linked snapshots of tranche master data and tranche repayment plans. It supports two exact table selectors; restoration is a delete-and-insert operation, not an incremental undo.

##### 1. Validate identity and dispatch

Require P_TX_FID, P_DOC_NO and P_TRANCHE_NO all non-NULL, otherwise invoke R. The tranche selector is declared VARCHAR2 and compared directly against tranche-number columns; conversion behavior depends on their data type. For a recognized table, accept LOGGING or RESTORING; any other mode, including NULL, enters the error branch. An unsupported or NULL table name does not enter either table branch and is not explicitly rejected after the identity check.

| Table selector | Snapshot table |
|---|---|
| LOAN_TRANCHE_PAYMENT_PLAN | LOAN_TRANCHE_PAYMENT_PLAN_LOG |
| LOAN_TRANCHE_INFO | LOAN_TRANCHE_INFO_LOG |

##### 2. LOGGING behavior

INSERT INTO the corresponding log using SELECT P_TX_FID, D.* from the live table, filtered by exact DOC_NO and TRANCHE_NO. The transaction identifier becomes the leading log field used for restoration. The insert relies on positional compatibility between live and log table definitions. It does not check that a row was captured, clear existing snapshots or explicitly prevent repeated snapshots for the same FID.

##### 3. RESTORING behavior

First delete live rows using P_DOC_NO and P_TRANCHE_NO. Then insert explicit columns selected from the log where LOG_TX_FID = P_TX_FID and TRANCHE_NO = P_TRANCHE_NO. The log SELECT does not repeat the document filter. The document is copied from the logged record. No pre-delete snapshot existence, source uniqueness or row-count validation is performed.

Example: if a tranche plan has changed from a 100 principal installment to 80, restoring a snapshot containing 100 deletes the current scoped plan and inserts the logged 100 row. If no matching snapshot exists, the method can delete the scoped plan without inserting replacement rows. This example assumes a valid snapshot and is not a runtime test.

##### 4. Explicitly restored columns

For the payment plan, restore DOC_NO, TRANCHE_NO, PLAN_DATE, ACC_TYPE, PAYMENT_AMOUNT, PAID_AMOUNT, IS_CLOSED, REMAIN_AMOUNT, PAID_DATE, OVERDUE_DATE, TRANSIT_DATE and SCHE_UPD_TYPE. FID and IS_GRACE_PAYMENT are not explicitly restored by this INSERT. Their post-insert values depend on the target schema and triggers.

For tranche information, restore transaction date/FID, document, type/number/original amount, payment-plan flag, maturity and grace dates, overdue/schedule/interest creation rules, payment day, interest convention/rates, last calculation date and first-calculation offset; all ten principal/interest/transit/overdue/penalty/virtual balance columns; last access and interest-commission calculation dates, TERM_TYPE, MAIN_TRANCHE_NO and MERGE_DATE. This is the active 33-column list, not an assurance that every possible schema column is restored.

##### 5. Transaction and recovery limits

No explicit COMMIT, ROLLBACK, local exception handler or log deletion. Multiple LOGGING calls can accumulate records unless constrained by the schema. A restore failure after DELETE requires caller-side transaction handling. The helper neither validates operation history nor reverses journals or package-level residuals. See [do_delete_operation](#do-delete-operation) for the higher-level recovery path.

**Source reference:** current Body lines 2970–3123; Specification lines 133–137.

**Signature**

```sql
procedure table_log_operation(p_doc_no     in varchar2,
                                p_tranche_no in varchar2,
                                p_table_name in varchar2,
                                p_tx_fid     in number,
                                p_oper_type  in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Required document used in snapshot selection and live DELETE; not repeated in restoring log SELECT |
| `p_tranche_no` | IN | Required tranche selector used for both live and log rows; declared VARCHAR2 |
| `p_table_name` | IN | Exact LOAN_TRANCHE_PAYMENT_PLAN or LOAN_TRANCHE_INFO; other values have no explicit dispatch error |
| `p_tx_fid` | IN | Required snapshot transaction identity; matches LOG_TX_FID on restore |
| `p_oper_type` | IN | LOGGING captures rows; RESTORING deletes scoped live rows then inserts selected logged columns |

**Dependencies:** LOAN_TRANCHE_PAYMENT_PLAN, LOAN_TRANCHE_PAYMENT_PLAN_LOG, LOAN_TRANCHE_INFO, LOAN_TRANCHE_INFO_LOG, R. See [Dependency register](dependencies.md).

**Errors:** NULL required identity or unsupported mode for a recognized table invokes R; SQL errors propagate; absent snapshots are not explicitly rejected. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-history-and-reversal)

<a id="delete-tranche"></a>
#### delete_tranche

**Type:** Procedure

**Description**

Physically deletes selected tranche records, transaction history and category rows. It is a short destructive helper, not a complete transaction reversal.

##### 1. Deletion sequence and selectors

Execute these four DELETE statements in order:

| Sequence | Target | Exact filter |
|---:|---|---|
| 1 | LOAN_TRANCHE_PAYMENT_PLAN | TRANCHE_NO = P_TX_FID |
| 2 | LOAN_TRANCHE_OPERATION_HISTORY | TX_FID = P_TX_FID |
| 3 | LOAN_TRANCHE_INFO | TRANCHE_NO = P_TX_FID |
| 4 | GAIA.LOAN_CATEGORY | OP_TX_FID = P_TX_FID |

The identifier is both the tranche number used by CREATE_TRANCHE and an operation transaction FID. The history DELETE is transaction-scoped rather than tranche-scoped: it can remove history for other tranches associated with the same FID, such as an immediate-merge destination. The category DELETE likewise uses operation FID rather than document/tranche. No document/date predicate or row-count test appears.

Example: for creation transaction 123, the first and third deletes target tranche 123, while the second targets every history row carrying TX_FID 123. If a separate main tranche has history with that transaction FID, that history row is also selected for deletion. No compensating balance movement is performed by this helper.

##### 2. Input and effects

No explicit NULL validation. NULL equality predicates normally match no rows. A nonexistent identifier may return normally after zero-row deletes. No snapshot restore, reversal posting, residual OPEN operation, separate balance update, contract validation or operation state change occurs here. The snapshot log tables are not directly deleted.

##### 3. Recovery boundary

No explicit COMMIT, ROLLBACK or exception handler. Constraint or other DML errors propagate, potentially after earlier statements have executed. Callers must establish the correct reversal sequence and transaction scope, particularly when a creation transaction also changed a preexisting tranche. Compare [table_log_operation](#table-log-operation), [create_tranche_history](#create-tranche-history) and [do_delete_operation](#do-delete-operation).

**Source reference:** current Body lines 3974–3981; Specification line 147.

**Signature**

```sql
procedure delete_tranche(p_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Creation/operation identifier; matched to tranche number, history transaction FID and category operation FID |

**Dependencies:** LOAN_TRANCHE_PAYMENT_PLAN, LOAN_TRANCHE_OPERATION_HISTORY, LOAN_TRANCHE_INFO, GAIA.LOAN_CATEGORY. See [Dependency register](dependencies.md).

**Errors:** No explicit business validation; DML and constraint failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-history-and-reversal)

<a id="do-delete-operation"></a>
#### do_delete_operation

**Type:** Procedure

**Description**

Reverses tranche operation by transaction ID. Uses tranche master/plan snapshot logs and history rows to restore previous state and reverse transaction-linked movements; delegates deletion where appropriate.

**Signature**

```sql
procedure do_delete_operation(p_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 5565–5626.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-history-and-reversal)

---

<a id="domain-integration-and-validation"></a>
## Integration and validation

Exposes APEX data and validates tranche repayment-plan consistency.

<a id="apex-krd2204-2-view"></a>
#### apex_krd2204_2_view

**Type:** Function

**Description**

Exposes the current session's tranche payment/account collection to SQL clients, including APEX KRD2204. It first returns the prepared allocation records and then supplements missing account types with tranche-balance-only records. It does not calculate a new payment allocation.

##### 1. Package-state prerequisite

The function has no parameters. It reads G_LOAN_ACCOUNTS, G_TRANCHE_NO and G_LOAN_INFO.LOAN_STATUS. All output logic is inside IF G_LOAN_ACCOUNTS IS NOT NULL. An atomically NULL collection produces no rows, even when a tranche has stored balances. An initialized empty collection can still enter the supplementary query.

Iterate indexes 1 through COUNT. PIPE ROW for each prepared account when G_TRANCHE_NO is NULL or the record's TRANCHE_NO equals it. Original record values, including payment amounts, payment routing and balance, are preserved. The code assumes accessible consecutive collection indexes.

##### 2. Supplement account types absent from the allocation

Select LOAN_TRANCHE_INFO by exact TRANCHE_NO = G_TRANCHE_NO; there is no document predicate. UNPIVOT the ten columns into NORM account types:

| Tranche columns | Account types |
|---|---|
| MAIN_AMOUNT, MAIN_TRS_AMOUNT | MAIN, MAIN_TRS |
| INT_AMOUNT, INT_TRS_AMOUNT | INT, INT_TRS |
| OVD_MAIN_AMOUNT, OVD_INT_AMOUNT | OVD_MAIN, OVD_INT |
| OVD_CALC_INT_AMOUNT, TRS_CALC_INT_AMOUNT | OVD_CALC_INT, TRS_CALC_INT |
| PEN_MAIN_AMOUNT, INT_VIRT_AMOUNT | PEN_MAIN, INT_VIRT |

Oracle's default UNPIVOT excludes NULL values, not zeros. Map each resulting account type from NORM to G_LOAN_INFO.LOAN_STATUS via LOAN_API.GET_ACC_TYPE_BY_STATUS. Keep only mapped types NOT IN the prepared collection's account types for the selected tranche. A NULL account type in that exclusion subquery can suppress supplementary rows.

When G_TRANCHE_NO is NULL, the first collection loop is unrestricted, but the supplementary exact-equality lookup normally returns no rows. The two output phases therefore have different NULL-selector semantics.

##### 3. Construct supplemental output

For each missing mapped account type, emit LOAN_API.G_LOAN_ACCOUNTS_REC_TYPE with BALANCE and PLAN_AMOUNT equal to the unpivoted stored amount, PYMT_AMOUNT = 0 and TRANCHE_NO = G_TRANCHE_NO. Set branch/customer/account coordinates, allocation type, partner indicator, payment routing and WITH_PAYMENT_PLAN to NULL. The displayed PLAN_AMOUNT in this branch is a balance copy, not an independently calculated due schedule amount.

Illustration: if the prepared records contain MAIN for a selected NORM tranche and stored INT_AMOUNT is 15, the supplemental record for INT has balance 15, plan amount 15 and payment zero, assuming valid mapping and no other INT record. The original MAIN record is returned unchanged.

##### 4. SQL consumption and effects

The result is pipelined; a consumer can query TABLE(LOAN_TRANCHE_API.APEX_KRD2204_2_VIEW()). SQL callers requiring ordering should use ORDER BY. No direct DML, COMMIT, ROLLBACK or local exception handler. Mapping or collection errors can propagate. The private APEX_KRD2204_2_PIVOT_VIEW is a separate helper that reconstructs balance/payment fields and is not called by this public function.

**Source reference:** current Body lines 2694–2764; Specification lines 117–118.

**Signature**

```sql
FUNCTION apex_krd2204_2_view RETURN loan_api.g_loan_accounts_tab
    PIPELINED;
```

**Parameters**

No parameters.

**Returns:** Pipelined LOAN_API.G_LOAN_ACCOUNTS_TAB containing prepared records and eligible missing-type supplemental records.

**Dependencies:** Session globals G_LOAN_ACCOUNTS, G_TRANCHE_NO, G_LOAN_INFO; LOAN_TRANCHE_INFO, LOAN_API.G_LOAN_ACCOUNTS_REC_TYPE, [LOAN_API.get_acc_type_by_status](../loan-api/api-reference.md#get-acc-type-by-status). See [Dependency register](dependencies.md).

**Errors:** No explicit local business error; invalid collection indexes or delegated account-type mapping failures may propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-integration-and-validation)

<a id="get-plan-error"></a>
#### get_plan_error

**Type:** Function

**Description**

Examines tranche plan consistency and accumulates diagnostic text, rather than changing the schedule. It reads loan and schedule details, compares tranche amounts with plan balances, uses configurable `MAX_INT_DIFF_CORR_AMOUNT` and stop/flow rate intervals for interest comparisons, and returns the combined errors when checks fail. Its local `add_error` logic stops appending after reaching its error-count threshold.

**Signature**

```sql
function get_plan_error(p_doc_no     varchar2,
                          p_check_type varchar2 default 'ALL',
                          p_date       date default glbl.getsysdate)
    return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_check_type` | IN | Controls the scope of repayment-plan validation (default ALL). |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 5815–6481.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-integration-and-validation)

<a id="do-plan-control"></a>
#### do_plan_control

**Type:** Procedure

**Description**

Validates a tranche-enabled loan's repayment-plan consistency by calling `get_plan_error(p_document_no, p_check_type, p_date)`. If that function returns diagnostic text, it raises an application error via `R`; otherwise it exits without altering the schedule. The tranche version does **not** perform the `LOAN_EOD_CONTROL_EXP` exclusion lookup used in the separate `LOAN_API.do_plan_control` implementation.

**Signature**

```sql
procedure do_plan_control(p_document_no in varchar2,
                            p_check_type  varchar2 default 'ALL',
                            p_date        date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_document_no` | IN | Loan document identifier to validate. |
| `p_check_type` | IN | Controls the scope of repayment-plan validation (default ALL). |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 6481–6494.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-integration-and-validation)

---

[← Back to Overview](README.md)


