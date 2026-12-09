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

Creates tranche and its repayment records. Loads KRD_ODEME_PLAN, tranche parameters and tranche type/term; checks configuration, creates base tranche values, generates schedule through loan_api.create_schedule and writes tranche master and payment-plan rows.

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
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_type` | IN | Tranche type supplied for creation. |
| `p_tracnhe_term` | IN | Tranche term supplied for creation (spelling follows package specification). |
| `p_tranche_amount` | IN | Requested tranche amount. |
| `p_int_amount` | IN | Signed change to regular interest balance. |
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 3421–3973.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-tranche-lifecycle)

<a id="do-merge-tranche"></a>
#### do_merge_tranche

**Type:** Procedure

**Description**

Selects active loan records and unmerged tranche rows (`MAIN_TRANCHE_NO IS NULL`) whose `MERGE_DATE` is on or before the requested date and whose combined principal, transit, interest, overdue, accrued and penalty balances are positive. For each selected row it allocates a transaction identifier, retrieves the base repayment schedule in `KRD_ODEME_PLAN`, and looks for the existing main tranche (`TRANCHE_NO = MAIN_TRANCHE_NO`); multiple matches are rejected. It then processes the merge against the tranche's principal and plan information, recording the required changes. It is eligibility-driven rather than a blanket merge of all tranches for a loan.

**Signature**

```sql
procedure do_merge_tranche(p_doc_no varchar2 default null,
                             p_date   date default glbl.getsysdate);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 3124–3421.*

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

Calculates interest and penalty at tranche level. Filters eligible loans by date, EOD/SOD, branch, document and tranche; evaluates balances, payment dates, calculation flags, product rates, overdue statuses, stop intervals and penalties. Posts generated amounts and stores calculation/history results.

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
| `p_min_id` | IN | Lower branch/processing range boundary. |
| `p_max_id` | IN | Upper branch/processing range boundary. |
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_eod_sod` | IN | End/start-of-day processing indicator. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 1777–2658.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-interest-and-penalties)

<a id="do-int-calculation-by-range"></a>
#### do_int_calculation_by_range

**Type:** Procedure

**Description**

Its loan cursor joins `KRD_TEKLIF_DETAY` and `KRD_TESIS`, selects active tranche-enabled loans with `INT_CALC_METHOD = 'BY_RANGE'`, excludes rows already processed for the effective date, applies document/branch filters, and requires nonzero MAIN/OVD_MAIN exposure in `CS_ACCOUNT` joined to `LOAN_ACC_TYPES_PR`. It then iterates tranche calculation records and produces the corresponding interest/accounting movements.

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
| `p_min_id` | IN | Lower branch/processing range boundary. |
| `p_max_id` | IN | Upper branch/processing range boundary. |
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 1057–1299.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-interest-and-penalties)

<a id="get-pen-info-for-calc"></a>
#### get_pen_info_for_calc

**Type:** Procedure

**Description**

Returns overdue principal and penalty days. Derives overdue principal amount and overdue-day count from tranche plan records at processing date, returning both via OUT parameters and checking for negative results.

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
| `p_date` | IN | Effective processing date (default: logical system date where declared). |
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_ovd_amount` | OUT | Returns overdue amount used for penalty calculation. |
| `p_calculated_pen_day_cnt` | OUT | Returns calculated penalty day count. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 1742–1777.*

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

Applies overdue and transit transitions. Prepares MAIN and INT movement queues for selected branch/document/tranche. Reads transition decisions, account mappings and balances; adjusts tranche plan entries and creates journal/history movements for eligible items.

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
| `p_min_id` | IN | Lower branch/processing range boundary. |
| `p_max_id` | IN | Upper branch/processing range boundary. |
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_date` | IN | Effective processing date (default: logical system date where declared). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 1299–1742.*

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

Reads loan master details. Finds matching KRD_TEKLIF_DETAY row for document and returns %ROWTYPE; explicitly raises application error on lookup failure.

**Signature**

```sql
function get_loan_info(p_doc_no in varchar2)
    return krd_teklif_detay%rowtype;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number identifying the target loan. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 2658–2676.*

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

Snapshots or restores tranche records. LOGGING saves tranche master or payment-plan rows into associated _LOG tables linked to transaction. RESTORING reconstructs prior data from logs for document/tranche/table; validates operation mode and transaction ID.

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
| `p_doc_no` | IN | Loan document number identifying the target loan. |
| `p_tranche_no` | IN | Tranche identifier to select or update. |
| `p_table_name` | IN | Tranche table selected for logging or restoring. |
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |
| `p_oper_type` | IN | Operation category or operation identifier. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 2969–3124.*

[↑ API Index](#api-index) · [↑ Functional area](#domain-history-and-reversal)

<a id="delete-tranche"></a>
#### delete_tranche

**Type:** Procedure

**Description**

Deletes transaction-associated tranche details. Short delete helper used within the recovery path; evaluate together with do_delete_operation and logging for full reversal effects.

**Signature**

```sql
procedure delete_tranche(p_tx_fid number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Transaction identifier used to associate the operation with its transaction history. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 3973–3982.*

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

Provides pipelined account/balance rows for APEX. Projects tranche balances into loan_api.g_loan_accounts_tab records, mapping account types by status; output is pipelined so SQL clients can consume table rows.

**Signature**

```sql
FUNCTION apex_krd2204_2_view RETURN loan_api.g_loan_accounts_tab
    PIPELINED;
```

**Parameters**

No parameters.

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified business/error conditions](error-handling.md).

*Source: supplied package body, lines 2693–2765.*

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


