# LOAN_CATEGORY_API — API Reference

[← Back to Overview](README.md)

**Public declarations:** 14 (11 procedures and 3 functions). Descriptions reflect the supplied package body. The long court-decision routine is summarized by its major business branches; it is not a line-by-line accounting specification.

<a id="api-index"></a>
## API Index

### [Category orchestration and classification](#domain-category-orchestration-and-classification)

**Procedures**
- [run_loan_category](#run-loan-category)
- [set_new_category](#set-new-category)
- [set_charge_off_status](#set-charge-off-status)

### [Court decisions and accounting](#domain-court-decisions-and-accounting)

**Procedures**
- [apply_court_decision](#apply-court-decision)
- [inst_accounting_data](#inst-accounting-data)
- [fill_acc_tab](#fill-acc-tab)

### [Charge-off and loan closure](#domain-charge-off-and-loan-closure)

**Procedures**
- [do_close_operation](#do-close-operation)
- [do_close_loans_ex](#do-close-loans-ex)

### [Payment collection and legacy IBS](#domain-payment-collection-and-legacy-ibs)

**Procedures**
- [collect_payment](#collect-payment)
- [get_pymt_info_from_ibs](#get-pymt-info-from-ibs)

**Functions**
- [is_payed](#is-payed)
- [has_payment](#has-payment)

### [Overdraft and portfolio lookup](#domain-overdraft-and-portfolio-lookup)

**Procedures**
- [change_ov_status](#change-ov-status)

**Functions**
- [is_guaarantee](#is-guaarantee)

---

<a id="domain-category-orchestration-and-classification"></a>
## Category orchestration and classification

<a id="run-loan-category"></a>
#### run_loan_category

**Type:** Procedure

**Description**

Runs configured loan-category routines through dynamic PL/SQL. It is a dispatcher, not a category eligibility evaluator or a scheduler with an independently defined execution order.

##### 1. Select configured routines

Read SP_LOAN_SUB_CATEGORY_PR using the sole active predicate PROC_NAME IS NOT NULL. No additional validity, category-code, subcategory-code, date or document filter appears in this cursor. There is no DISTINCT or ORDER BY; duplicate configured rows can therefore trigger repeated invocations, and the routine does not guarantee a particular execution sequence.

##### 2. Construct and execute the call

For every selected row, concatenate the literal prefix "begin loan_category_api.", the stored PROC_NAME and the suffix " end;" into a local VARCHAR2(100) variable. Execute the resulting anonymous PL/SQL block using EXECUTE IMMEDIATE. The stored configuration must contain a syntactically suitable invocation fragment, including any required parentheses, arguments and statement terminator. The dispatcher does not append a semicolon between the configured fragment and END, bind arguments, or validate the routine against a fixed allowlist.

For illustration only, a configured fragment set_charge_off_status; produces a call to the public SET_CHARGE_OFF_STATUS procedure with its declared defaults. The actual configured PROC_NAME values are not supplied, so the set of routines executed in production cannot be inferred from this example.

##### 3. State, ordering and failure behavior

Each call executes in the current session and can use the package's session state. The package-level L_DATE is initialized from GLBL.GETSYSDATE when the package state is instantiated; this dispatcher does not refresh it. There is no per-row exception handler, explicit COMMIT or ROLLBACK, or result aggregation. A malformed fragment, unavailable routine, string exceeding the local buffer, or propagated execution error can stop subsequent calls. Transaction effects are determined by the invoked routine and its delegates; this wrapper does not guarantee atomicity of the whole configured batch.

An empty cursor returns normally without executing a call. Review configuration ownership and invocation text in the target environment rather than assuming a particular job order or default list.

**Source reference:** current LOAN_CATEGORY_API Body lines 3–17; Specification line 3.

**Signature**

```sql
procedure run_loan_category;
```

**Parameters**

None.

**Dependencies:** SP_LOAN_SUB_CATEGORY_PR, dynamic PL/SQL execution; configured LOAN_CATEGORY_API calls (actual targets require configuration review). See [Dependency register](dependencies.md).

**Errors:** No explicit local validation or exception handler; buffer, parse and called-routine errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-category-orchestration-and-classification)

<a id="set-new-category"></a>
#### set_new_category

**Type:** Procedure

**Description**

Creates a new loan category history row after end-dating all currently open rows of the same document and category. It does not directly transfer money, update the loan's core status, or validate that the category is configured.

##### 1. Close existing category rows

UPDATE LOAN_CATEGORY where DOC_NO = P_DOC_NO, CATEGORY_CODE = P_CAT_CODE and CATEGORY_END_DATE IS NULL. Set CATEGORY_END_DATE to the package-level L_DATE, which is initialized from GLBL.GETSYSDATE when package state is instantiated (Body line 3). This is not P_START_DATE and is not a fresh logical-date lookup inside the procedure.

Every matching open row is updated; the subcategory is not part of the predicate. Other categories of the same loan and already ended rows are unaffected by this UPDATE.

The UPDATE is wrapped in a NO_DATA_FOUND handler that does nothing. Ordinary zero-row UPDATE does not raise NO_DATA_FOUND; therefore no existing open row is required and no row-count condition controls the subsequent INSERT.

##### 2. Insert the replacement category

Insert one row into LOAN_CATEGORY with the following explicitly populated columns:

| Column | Value |
|---|---|
| CATEGORY_CODE | P_CAT_CODE |
| CATEGORY_SUB_CODE | P_SUB_CAT_CODE |
| DOC_NO | P_DOC_NO |
| CATEGORY_BEGIN_DATE | P_START_DATE |
| OPER_ID | NVL(P_USER_ID, GLBL_FWK.GET_USER_NAME) |

The declared P_TX_FID parameter is not referenced by the active body. In particular, OP_TX_FID, FK_ID and CATEGORY_END_DATE are not explicitly supplied in this INSERT. Their resulting values depend on the deployed table defaults and triggers. Do not describe this method as recording a supplied transaction FID.

##### 3. Effective dates and repeated requests

The default P_START_DATE is GLBL.GETSYSDATE from the public declaration. An explicit start date is inserted as supplied, even if earlier or later than the date used to close the old rows. The method does not enforce equal boundaries, chronology, a single active row or a no-overlap rule.

Example: assume the package-level date is 10 December 2026, an existing open category 702/subcategory 3, and a request for category 702/subcategory 4 with P_START_DATE = 12 December 2026. The existing row is end-dated 10 December, and the new row begins 12 December. This illustrates the two independent dates; it is not a runtime test or a statement about inclusive/exclusive category intervals.

There is no check for the same existing subcategory: a repeated request can end-date current matching rows and insert another record, subject to schema constraints.

##### 4. Private companion: SET_CATEGORY_CLOSE_DATE

The Body-only procedure SET_CATEGORY_CLOSE_DATE accepts P_DOC_NO VARCHAR2, P_CAT_CODE NUMBER and P_CLOSE_DATE DATE DEFAULT NULL. It updates all open rows matching the document and category, assigning CATEGORY_END_DATE = NVL(P_CLOSE_DATE,L_DATE). Unlike SET_NEW_CATEGORY, it accepts an explicit end date and does not insert a new row. It has no row-count validation, explicit COMMIT, ROLLBACK or exception handler. It is absent from the Specification and is not a public API declaration. No active direct call site was found in the supplied Body by exact-name search; configured external invocation is not established.

Private helper source: current Body lines 9508–9519.

##### 5. Transaction and validation limits

No explicit COMMIT or ROLLBACK in SET_NEW_CATEGORY. No mandatory-input, category-existence or document-existence check appears before DML. NULL document/category equality will not match ordinary rows in the UPDATE, but the INSERT still receives its supplied values. Schema constraints, user-name resolution and other failures can propagate; the caller owns rollback handling if an INSERT fails after the UPDATE. No database runtime test was performed.

**Source reference:** current Body lines 9475–9506; Specification lines 21–26.

**Signature**

```sql
procedure set_new_category(p_doc_no in varchar2, p_cat_code in number, p_sub_cat_code in number, p_tx_fid in number default null, p_start_date in date default glbl.getsysdate, p_user_id in varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Exact loan document for the old-row UPDATE and new-row INSERT; NULL is not a wildcard |
| `p_cat_code` | IN | Category code used in both closing existing rows and inserting a new row |
| `p_sub_cat_code` | IN | New subcategory code; does not restrict the preceding UPDATE |
| `p_tx_fid` | IN | Declared transaction identifier; not used by the active implementation |
| `p_start_date` | IN | New row begin date; default GLBL.GETSYSDATE; does not determine old-row end date |
| `p_user_id` | IN | Inserted OPER_ID; NULL falls back to GLBL_FWK.GET_USER_NAME |

**Dependencies:** LOAN_CATEGORY, GLBL.GETSYSDATE (package date and default argument), GLBL_FWK.GET_USER_NAME; private SET_CATEGORY_CLOSE_DATE is a related but separate helper. See [Dependency register](dependencies.md).

**Errors:** No explicit business validation; schema/DML/user resolution errors may propagate. The NO_DATA_FOUND handler around UPDATE does not turn zero-row updates into an error. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-category-orchestration-and-classification)

<a id="set-charge-off-status"></a>
#### set_charge_off_status

**Type:** Procedure

**Description**

Builds a rule-driven charge-off candidate list and applies category 702 subcategory changes to selected loans. Despite its name, the active implementation directly changes the category table; it does not itself post a charge-off journal, change loan account types or update KRD_TEKLIF_DETAY.LOAN_STATUS.

##### 1. Initialize processing identity

At invocation, obtain one L_TX_FID from TRN_BROKER.GET_ID, capture GLBL.GETSYSDATE as L_SYSDATE and obtain the current user from GLBL_FWK.GET_USER_NAME. The same FID, date and user are reused across all candidates in this execution. No GLBL_TRANSACTION registration appears directly in this procedure.

##### 2. Select rule definitions

Read LOAN_CHARGE_OFF_PARAMETERS using VALID = Y, PARAM_CODE = NVL(P_PARAM_CODE,PARAM_CODE) and PARAM_CODE != 1. NULL P_PARAM_CODE therefore permits all non-NULL active codes other than 1 at the preparation stage. The public selector is VARCHAR2, whereas the dynamic block declares its rule code as NUMBER; the code relies on compatible values and conversions.

There is no ORDER BY, no fixed list of qualifying product/status codes beyond the exclusion, and no direct loan-closure filter independent of the configured PARAM_QUERY.

##### 3. Build the candidate worklist

For each rule, construct an anonymous PL/SQL block in L_SQL, declared using LOAN_CHARGE_OFF_PARAMETERS.PARAM_QUERY%TYPE. Bind the captured logical date, selected rule code and optional document to local variables in that block. Concatenate the stored PARAM_QUERY into the document-membership subquery.

Insert into LOAN_CHARGE_OFF_LIST by positional SELECT from KRD_TEKLIF_DETAY with these six values: NULL, processing date, SENED_NO, SUBE_KOD, MUSTERI_NO and rule code. Column names are not explicitly provided by the INSERT; physical positional compatibility must be confirmed from the schema.

A loan qualifies when:
- No worklist row already exists with the same TRN_DATE and DOCUMENT_NO.
- Its SENED_NO matches the optional document selector using equality to NVL.
- Its SENED_NO is returned by the configured PARAM_QUERY.

The duplicate check does not include rule code. If multiple rules match the same loan during one run, the first successful insertion can block later rules for that same date/document; rule order is not guaranteed. This is a source-level selection property, not proof of a uniqueness constraint or concurrency protection.

The configured query text is executable SQL, not a bind value. The actual eligibility predicates, their correctness and access restrictions require configuration inspection. The block catches execution errors inside the INSERT and invokes R with a message identifying the rule code and asking that its SELECT be checked. Parse or other failures outside that handler can propagate. After EXECUTE IMMEDIATE, call P(L_SQL); the actual behavior of this external utility is not established by the package.

##### 4. Read same-date worklist candidates

Read all LOAN_CHARGE_OFF_LIST rows matching TRN_DATE = L_SYSDATE, USED_PARAM_CODE = NVL(P_PARAM_CODE,USED_PARAM_CODE) and DOCUMENT_NO = NVL(P_DOC_NO,DOCUMENT_NO). This stage is not limited to rows inserted by the current invocation. It does not repeat VALID = Y or PARAM_CODE != 1, and does not re-run the configured eligibility query.

Consequently preexisting same-date candidates can be applied, including a stored code 1 when the requested selector permits it. A NULL stored code/document does not satisfy its corresponding equality predicate. No worklist cleanup, processed flag or row lock is performed here.

##### 5. Determine the target subcategory

| Worklist USED_PARAM_CODE | Target CATEGORY_CODE | Target CATEGORY_SUB_CODE |
|---|---:|---:|
| 3 | 702 | 4 |
| Other non-NULL code | 702 | 3 |

These are the exact active mappings. Human-readable subcategory names or regulatory meaning must be verified from the category configuration; the code alone establishes the numeric mappings.

##### 6. Apply category mutation

UPDATE LOAN_CATEGORY for the candidate document and CATEGORY_CODE = 702, setting CATEGORY_SUB_CODE to the derived value, OP_TX_FID = L_TX_FID and CATEGORY_BEGIN_DATE = L_SYSDATE. The predicate does not restrict CATEGORY_END_DATE IS NULL. Therefore matching historical/ended rows as well as currently open rows may be updated; existing end dates and OPER_ID are not changed.

If SQL%ROWCOUNT = 0, INSERT the category code, derived subcategory, document, NULL FK_ID, current FID, begin date, NULL end date and current user. Unlike SET_NEW_CATEGORY, this is an update-in-place or insert operation, not an end-date-and-insert history pattern.

Example: a same-date candidate for document A with code 3 changes matching category 702 rows to subcategory 4; a candidate with code 2 changes them to subcategory 3. If no 702 row exists, the method inserts an open row with the applicable code. The example assumes valid configuration and no conflicting worklist entries.

##### 7. Re-execution and transaction boundaries

The worklist duplicate check suppresses a new candidate for an already listed date/document, but the second loop can apply that existing candidate again and overwrite its category FID/begin date. There is no explicit prevention of repeated category application or guarantee of deterministic conflict resolution.

No explicit COMMIT, ROLLBACK, accounting call, final plan control or outer exception handler. Worklist and category DML remain subject to the caller's transaction and the behavior of external helpers. No runtime claim is made about rule SQL, actual affected rows, concurrency, or the R/P utility contracts.

**Source reference:** current Body lines 8544–8653; Specification lines 7–8.

**Signature**

```sql
procedure set_charge_off_status(p_param_code in varchar2 default null, p_doc_no in varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_param_code` | IN | Optional rule selector applied to preparation and same-date worklist reading; preparation excludes code 1 but worklist reading does not |
| `p_doc_no` | IN | Optional document selector applied to both candidate preparation and category application |

**Dependencies:** LOAN_CHARGE_OFF_PARAMETERS, LOAN_CHARGE_OFF_LIST, KRD_TEKLIF_DETAY, LOAN_CATEGORY, TRN_BROKER.GET_ID, GLBL.GETSYSDATE, GLBL_FWK.GET_USER_NAME, dynamic PARAM_QUERY, R and P. See [Dependency register](dependencies.md).

**Errors:** Dynamic INSERT handler invokes R with rule-code context; parse, conversion, DML and other errors may propagate; no outer rollback handler. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-category-orchestration-and-classification)

---

<a id="domain-court-decisions-and-accounting"></a>
## Court decisions and accounting

<a id="apply-court-decision"></a>
#### apply_court_decision

**Type:** Procedure

**Description**

Processes `LOAN_COURT_DECISION_LIST` entries whose `PROCESS_STATUS = 'N'` and `TX_FID = p_txfid`, optionally restricted by contract. Each entry resolves `KRD_TEKLIF_DETAY`, `LOAN_ACCOUNTS`, payment-account data and currency conversion. The procedure compares principal, interest, penalty and legal-expense components with the declared total and records inconsistencies in `SS_KRD22060_0_LOG`. For the applicable decision branch it deducts payments made since the decision date using both legacy IBS totals and GNI `LOAN_OPERATION_HISTORY`, with the result floored at zero. It evaluates product-specific exceptions and current balance components, constructs debit/credit reclassification entries for eligible amounts, and uses shared loan/accounting services to apply the decision and record its outcome. The detailed posting path depends on decision type, product, loan status and the component being adjusted; it is not a single universal write-off rule.

**Signature**

```sql
procedure apply_court_decision(p_contract_no in varchar2, p_txfid in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_contract_no` | IN | Court-decision contract number; optional filter of pending records. |
| `p_txfid` | IN | Transaction batch identifier matching pending court-decision rows. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

<a id="inst-accounting-data"></a>
#### inst_accounting_data

**Type:** Procedure

**Description**

Inserts a debit/credit entry record into `LOAN_COURT_DECISION_ACCOUNTING_INFO`, keyed by the court-decision transaction and recording debit/credit account and subaccount, transaction amount, local-currency amount and description. This stages accounting details for subsequent retrieval; it does not itself post a GL journal.

**Signature**

```sql
procedure inst_accounting_data(p_tx_fid in number, p_dr_acc in number, p_dr_sub in number, p_cr_acc in number, p_cr_sub in number, p_amount in number, p_amount_lc in number default null, p_desc in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Transaction identifier used for history or accounting linkage. |
| `p_dr_acc` | IN | Debit account number. |
| `p_dr_sub` | IN | Debit subaccount number. |
| `p_cr_acc` | IN | Credit account number. |
| `p_cr_sub` | IN | Credit subaccount number. |
| `p_amount` | IN | Transaction-currency accounting amount. |
| `p_amount_lc` | IN | Local-currency accounting amount, if supplied. |
| `p_desc` | IN | Accounting-entry description. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

<a id="fill-acc-tab"></a>
#### fill_acc_tab

**Type:** Procedure

**Description**

Selects saved court-decision accounting records by `p_tx_fid`, resolves loan/customer context as required, and maps each row into `LOAN_API.G_ENTRIES_LIST_REC`. Returns the assembled `LOAN_API.G_ENTRIES_LIST_TAB` via the OUT parameter for later journal posting.

**Signature**

```sql
procedure fill_acc_tab(p_tx_fid in number, p_acc_tab out loan_api.g_entries_list_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Transaction identifier used for history or accounting linkage. |
| `p_acc_tab` | OUT | OUT: collection of loan journal entry records. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

---

<a id="domain-charge-off-and-loan-closure"></a>
## Charge-off and loan closure

<a id="do-close-operation"></a>
#### do_close_operation

**Type:** Procedure

**Description**

Uses configured auto-closure parameters and candidate records in `LOAN_EOD_AUTO_CLOSE` to find loans eligible for closure. Inputs can restrict rule, document, branch range and execution mode. It reads loan and account balances, checks the rule-dependent conditions, builds required accounting entries and invokes shared loan-closing services. Eligibility and posting depend on the selected configured rule.

**Signature**

```sql
procedure do_close_operation(p_param_code in varchar2 default null, p_doc_no in varchar2 default null, p_min_id in number default null, p_max_id in number default null, p_run_type in varchar2 default 'ALL');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_param_code` | IN | Configured rule/parameter code; NULL selects all applicable rules. |
| `p_doc_no` | IN | Loan document number; optionally narrows processing when defaulted to NULL. |
| `p_min_id` | IN | Lower branch/range boundary. |
| `p_max_id` | IN | Upper branch/range boundary. |
| `p_run_type` | IN | Controls the auto-close run scope (default ALL). |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-charge-off-and-loan-closure)

<a id="do-close-loans-ex"></a>
#### do_close_loans_ex

**Type:** Procedure

**Description**

Processes the extended auto-close candidates using `LOAN_EOD_AUTO_CLOSE_PARAMETERS` and `LOAN_EOD_AUTO_CLOSE`, optionally for one loan. It checks loan attributes and collateral relationships (including `KRD_SCOR_TEMINAT_ALAKA_C`) before preparing closure entries and invoking shared loan operations. This is an additional closure path, not a simple alias of `do_close_operation`.

**Signature**

```sql
procedure do_close_loans_ex(p_doc_no in varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number; optionally narrows processing when defaulted to NULL. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-charge-off-and-loan-closure)

---

<a id="domain-payment-collection-and-legacy-ibs"></a>
## Payment collection and legacy IBS

<a id="collect-payment"></a>
#### collect_payment

**Type:** Procedure

**Description**

Builds payment-collection candidates from `LOAN_PAYMENT_COLLECT_TEMP_LIST`, loan schedules and loan/customer account data, optionally filtered by document and customer. It checks collection exceptions, guarantee relationships, account balances and applicable product/payment rules. For eligible amounts it prepares debit/credit posting entries and records collection processing through the relevant banking routines and tracking tables. An eligible loan does not necessarily produce a collection if no usable payer balance is available.

**Signature**

```sql
procedure collect_payment(p_doc_no in varchar2 default null, p_cust_no in number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number; optionally narrows processing when defaulted to NULL. |
| `p_cust_no` | IN | Customer number to filter collection or close overdraft loans. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

<a id="is-payed"></a>
#### is_payed

**Type:** Function

**Description**

Calls `IBS.GET_CRD_PERC_ACCOUNTING_SUM` for the specified credit account and period from `p_begin_date` to the package's migration cutoff. Returns a PL/SQL Boolean according to whether the amount is nonzero. Because its result is `BOOLEAN`, callers must use PL/SQL rather than ordinary SQL projection.

**Signature**

```sql
function is_payed(p_acc in number, p_begin_date in date) return boolean;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_acc` | IN | IBS account identifier checked for payment. |
| `p_begin_date` | IN | Beginning of the IBS payment lookup interval. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

<a id="get-pymt-info-from-ibs"></a>
#### get_pymt_info_from_ibs

**Type:** Procedure

**Description**

Reads legacy IBS / DWMAIN accounting transactions for the contract from `p_start_date`, classifies relevant movements into principal, interest, penalty and legal-expense components, and returns four aggregated amounts through OUT parameters. Contract/account and historical-transaction mapping influence which entries are included.

**Signature**

```sql
procedure get_pymt_info_from_ibs(p_cont_no in varchar2, p_start_date in date, p_main_amnt out number, p_int_amnt out number, p_pen_amnt out number, p_legal_amnt out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cont_no` | IN | Legacy credit contract number. |
| `p_start_date` | IN | Effective category date or historical payment search start date, depending on the routine. |
| `p_main_amnt` | OUT | OUT: total principal payments found in IBS. |
| `p_int_amnt` | OUT | OUT: total interest payments found in IBS. |
| `p_pen_amnt` | OUT | OUT: total penalty payments found in IBS. |
| `p_legal_amnt` | OUT | OUT: total legal-expense payments found in IBS. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

<a id="has-payment"></a>
#### has_payment

**Type:** Function

**Description**

Aggregates qualifying legacy IBS/DWMAIN payment history for the supplied contract over a lookback window beginning 36 months before the package's logical processing date. Returns a character indicator (`Y` when matching paid amount is found, otherwise `N`), rather than an amount.

**Signature**

```sql
function has_payment(p_cont_no in varchar2) return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cont_no` | IN | Legacy credit contract number. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

---

<a id="domain-overdraft-and-portfolio-lookup"></a>
## Overdraft and portfolio lookup

<a id="change-ov-status"></a>
#### change_ov_status

**Type:** Procedure

**Description**

Rejects a null customer number with an application error; otherwise delegates the customer's overdraft-loan closing action to `GAIA.LOAN_API.CREATE_OVERDRAFTS` using `p_oper_type => 'CLOSE_LOAN'`. It does not directly implement the overdraft account update.

**Signature**

```sql
procedure change_ov_status(p_cust_no in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cust_no` | IN | Customer number to filter collection or close overdraft loans. |

**Dependencies:** [Dependency register](dependencies.md).

**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdraft-and-portfolio-lookup)

<a id="is-guaarantee"></a>
#### is_guaarantee

**Type:** Function

**Description**

Queries `LOAN_PORTFOLIO` by loan document number and maps `LOAN_TYPE = 'QN'` to `1`; all other matched types return `0`. The function uses a single-row lookup, so an absent or non-unique matching row follows the corresponding Oracle exception behavior.

**Signature**

```sql
function is_guaarantee(p_doc_no in varchar2) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Loan document number; optionally narrows processing when defaulted to NULL. |

**Dependencies:** [Dependency register](dependencies.md).


**Errors:** [Verified conditions](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdraft-and-portfolio-lookup)

---
[← Back to Overview](README.md)
