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

Checks whether the legacy IBS accounting-sum service returns a nonzero amount for a specified credit-side account and date interval. It returns a Boolean, not a payment amount or a contract-level settlement status.

##### 1. Delegate the historical accounting query

Call IBS.GET_CRD_PERC_ACCOUNTING_SUM with the following named arguments:

| Delegated argument | Value |
|---|---|
| P_DEBIT_ACCOUNT | NULL |
| P_CREDIT_ACCOUNT | P_ACC |
| P_BEGIN_DATE | P_BEGIN_DATE |
| P_END_DATE | Package-level L_MIG_DATE (8 November 2025) |

The package does not independently query the history tables in this method. NULL debit selector semantics, account matching, transaction classification and exact inclusivity of the delegated end date are determined by the IBS routine, whose implementation was not supplied. Do not infer an exclusive end-date predicate from the other methods.

##### 2. Interpret the returned amount

Apply NVL(L_AMOUNT,0) != 0. Both positive and negative nonzero results return TRUE. Zero and NULL return FALSE. This is a nonzero net-result test, not a positive-payment check or a count of historical transactions. A sum of offsetting movements can therefore return FALSE if the delegate returns zero.

| Hypothetical IBS return | Result |
|---:|---|
| 125 | TRUE |
| -25 | TRUE |
| 0 | FALSE |
| NULL | FALSE |

The examples illustrate the local Boolean decision; they do not assert how IBS produces those values.

##### 3. Input and execution boundaries

Pass the supplied account and start date unchanged, without checking NULL values, date order or whether the start precedes migration. No explicit DML, COMMIT, ROLLBACK or local exception handler. Delegated errors propagate. Use the PL/SQL BOOLEAN return in an appropriate PL/SQL caller; SQL compatibility depends on the Oracle version and interface.

Compare [has_payment](#has-payment), which checks a strictly positive aggregate over a different contract-level query, and [get_pymt_info_from_ibs](#get-pymt-info-from-ibs), which returns four classified amounts.

**Source reference:** current LOAN_CATEGORY_API Body lines 3–4 and 9521–9534; Specification line 28.

**Signature**

```sql
function is_payed(p_acc in number, p_begin_date in date) return boolean;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_acc` | IN | Account selector forwarded unchanged as P_CREDIT_ACCOUNT to the IBS sum routine |
| `p_begin_date` | IN | Beginning date forwarded unchanged; end date is the package migration cutoff |

**Returns:** BOOLEAN: TRUE for any nonzero returned amount; FALSE for zero or NULL.

**Dependencies:** IBS.GET_CRD_PERC_ACCOUNTING_SUM; package-level L_MIG_DATE. See [Dependency register](dependencies.md).

**Errors:** No local validation or handler; delegated failures propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

<a id="get-pymt-info-from-ibs"></a>
#### get_pymt_info_from_ibs

**Type:** Procedure

**Description**

Aggregates legacy IBS/DWMAIN accounting movements into four payment components: principal, interest, penalty and legal expenses. It is a read-only historical accessor used by court-decision processing, not a current loan-balance or GNI payment query.

##### 1. Resolve the linked credit and settlement accounts

The inner query uses INNER JOIN throughout:

| Object | Join condition / role |
|---|---|
| IBS.CREDIT_CONTRACT CC | Source credit contract |
| IBS.OBJECT_ACCOUNT OA | OA.OBJECT_ID = CC.ID |
| IBS.ACCOUNT AC | AC.ID = OA.ACCOUNT_ID; identifies credit-side account number |
| IBS.CREDIT_SETTLEMENT_LINK SL | SL.OBJECT_ID = CC.ID and SL.TYPE_LINK = 0 |
| IBS.DEPOSIT_CONTRACT DC | DC.ID = SL.SETTLEMENT_ID; identifies linked payer contract |
| DWMAIN.DARHDOC_DBT@DW2_USERS DA | DA.T_ACCOUNT_PAYER = DC.CONTRACT_NUMBER and DA.T_ACCOUNT_RECEIVER = AC.ACCOUNT_NUMBER |
| IBS.ACCOUNT_CATEGORY_TYPE ACT | ACT.ID = OA.CATEGORY_ID |

Only rows satisfying every join are included. The account-category-type join verifies that a matching category row exists; classification itself uses OA.CATEGORY_ID. The source includes a comment about a database-link change on 16 December 2025; the active link is DW2_USERS.

The query has no DISTINCT, transaction-ID deduplication or reversal-state filter. Multiple matching links or mappings can multiply accounting rows; actual cardinality must be checked against deployed data and constraints.

##### 2. Contract and historical date scope

Use CC.CONTRACT_NUMBER = NVL(P_CONT_NO,CC.CONTRACT_NUMBER). A non-NULL input restricts the query to that exact contract. NULL permits all qualifying non-NULL contract numbers; it is not a missing-input error.

Select DA.T_DATE_CARRY >= P_START_DATE and DA.T_DATE_CARRY < L_MIG_DATE. The lower bound is inclusive; the package migration cutoff is 8 November 2025 at midnight and is exclusive. There is no TRUNC on the transaction date or additional upper date bound. A NULL start date or start at/after the cutoff yields no matching rows under ordinary SQL date semantics.

##### 3. Classification by IBS account category

The DECODE expression maps the object-account category IDs exactly as follows:

| Output component | IBS CATEGORY_ID values |
|---|---|
| MAIN | 1101, 1103, 1104 |
| INT | 1105, 1107, 1124 |
| PEN | 1110, 1112 |
| LEGAL | 1115, 1116 |

Other category IDs produce NULL EXP_TYPE because the DECODE has no explicit default. These rows are not filtered out by the WHERE clause if they satisfy the joins; they contribute zero to each outer CASE expression.

##### 4. Calculate four independent totals

For each component X use SUM(CASE EXP_TYPE WHEN X THEN T_SUM ELSE 0 END), returning the result directly into the corresponding OUT parameter. The method uses the signed T_SUM value, without ABS, currency conversion, rounding or per-row NVL in the matching branch. No total is clamped to zero.

The aggregate is over the entire selected row set, not grouped by contract, account or currency. An empty result set gives NULL for all four SUM expressions. If rows exist but none belongs to a particular component, its aggregate is zero. A matching row with NULL T_SUM contributes NULL to that component; SUM ignores NULL values, so the exact output depends on other rows.

Example: suppose the selected history has category 1101 amount 100, category 1103 amount -10, category 1105 amount 20, category 1110 amount 5 and category 1116 amount 3. The four outputs are MAIN 90, INT 20, PEN 5 and LEGAL 3. An additional qualifying unmapped category contributes zero to each total. These are hypothetical rows, not executed database results.

##### 5. Caller and migration relationship

The ED branch of [apply_court_decision](#apply-court-decision) calls this method with the court decision date and combines the returned legacy components with selected GNI LOAN_OPERATION_HISTORY payments, normalizing NULLs at that caller. The accessor itself neither combines GNI movements nor checks whether the court debt is fully paid. The downstream caller determines conversion and deduction rules.

Unlike [has_payment](#has-payment), which sums all joined history regardless of the above classification, this procedure reports only the four mapped components.

##### 6. Exceptions and transaction boundary

The nested WHEN OTHERS catches query failures and invokes RAISE_APPLICATION_ERROR(-20001) with a message identifying the contract. The original SQLERRM is not explicitly included. A no-row aggregate is not NO_DATA_FOUND and is not converted into an application error by this block.

No explicit DML, COMMIT or ROLLBACK. Availability of IBS objects, DW2_USERS, grants, mapping cardinality and actual historical totals requires target-environment verification.

**Source reference:** current Body lines 3–4, 260–265 and 9536–9617; Specification lines 30–35.

**Signature**

```sql
procedure get_pymt_info_from_ibs(p_cont_no in varchar2, p_start_date in date, p_main_amnt out number, p_int_amnt out number, p_pen_amnt out number, p_legal_amnt out number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cont_no` | IN | Optional legacy contract number; NULL aggregates all qualifying non-NULL contract numbers |
| `p_start_date` | IN | Inclusive historical carrying-date lower bound; package migration cutoff is exclusive |
| `p_main_amnt` | OUT | OUT signed sum of mapped principal movements; may be NULL |
| `p_int_amnt` | OUT | OUT signed sum of mapped interest movements; may be NULL |
| `p_pen_amnt` | OUT | OUT signed sum of mapped penalty movements; may be NULL |
| `p_legal_amnt` | OUT | OUT signed sum of mapped legal-expense movements; may be NULL |

**Dependencies:** IBS.CREDIT_CONTRACT, IBS.OBJECT_ACCOUNT, IBS.ACCOUNT, IBS.CREDIT_SETTLEMENT_LINK, IBS.DEPOSIT_CONTRACT, IBS.ACCOUNT_CATEGORY_TYPE, DWMAIN.DARHDOC_DBT@DW2_USERS; package L_MIG_DATE. See [Dependency register](dependencies.md).

**Errors:** Caught query errors are replaced by application error -20001 identifying the contract. Empty aggregates return NULL, not an error. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

<a id="has-payment"></a>
#### has_payment

**Type:** Function

**Description**

Returns a character indicator of whether the signed aggregate of qualifying legacy accounting movements is strictly positive within a package-date-derived historical window. It does not determine whether any individual payment occurred, nor does it read current GNI payment history.

##### 1. Establish the historical window

The package initializes L_DATE from GLBL.GETSYSDATE when its state is instantiated, and L_MIG_DATE to 8 November 2025. The function declares L_BDATE as TO_DATE(ADD_MONTHS(L_DATE,-36),'dd.mm.yyyy').

ADD_MONTHS returns a DATE, so passing it to TO_DATE entails an implicit DATE-to-character conversion before applying the supplied format. The resulting interpretation depends on session NLS settings and may fail or differ from the intended date; the code does not simply use ADD_MONTHS directly. The window is relative to the stored package date, not a fresh per-call GLBL.GETSYSDATE and not 36 months before migration.

Assuming the conversion produces the intended date and L_DATE is 10 December 2026, the lower bound is 10 December 2023. The actual upper bound remains the exclusive 8 November 2025 migration cutoff, rather than the current processing date.

##### 2. Select matching legacy movements

Use the same INNER JOIN chain as [get_pymt_info_from_ibs](#get-pymt-info-from-ibs): credit contract, object account, account, TYPE_LINK = 0 credit settlement link, linked deposit contract, remote DWMAIN accounting history through DW2_USERS and account-category type.

Match the payer to the deposit contract number and receiver to the account number. Apply optional contract equality to NVL(P_CONT_NO,CC.CONTRACT_NUMBER), inclusive T_DATE_CARRY >= L_BDATE and exclusive T_DATE_CARRY < L_MIG_DATE.

NULL contract input broadens the query to qualifying non-NULL contract numbers. There is no DISTINCT, explicit reversal-state test or restriction to the ten category IDs used by the four-component accessor. Any category with the required join can contribute. If the derived lower bound reaches or exceeds the cutoff, the date window is empty.

##### 3. Aggregate and determine the indicator

Calculate L_TOTAL = SUM(NVL(T_SUM,0)) over the selected rows. Initialize L_FINAL to N; assign Y only when L_TOTAL > 0.

| Aggregate | Returned indicator |
|---:|---|
| Positive | Y |
| Zero | N |
| Negative | N |
| NULL (empty row set) | N |

For example, joined movements +100 and -100 give a zero sum and return N even though individual nonzero transactions exist. An unmapped category with a positive movement may contribute to Y here without contributing to the classified outputs of GET_PYMT_INFO_FROM_IBS. These are conditional arithmetic examples.

##### 4. Return and exception handling

Return the literal Y or N through VARCHAR2. No direct DML, COMMIT, ROLLBACK or local exception handler. Declaration-time date conversion errors, remote database-link errors and other SQL failures can propagate; they are not converted into N. Actual transaction eligibility and join multiplicity depend on deployed data.

**Source reference:** current Body lines 3–4 and 9729–9760; Specification line 39.

**Signature**

```sql
function has_payment(p_cont_no in varchar2) return varchar2;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cont_no` | IN | Optional exact legacy contract number; NULL combines qualifying non-NULL contract numbers |

**Returns:** VARCHAR2: Y only for a strictly positive aggregate; N for zero, negative or NULL.

**Dependencies:** IBS.CREDIT_CONTRACT, IBS.OBJECT_ACCOUNT, IBS.ACCOUNT, IBS.CREDIT_SETTLEMENT_LINK, IBS.DEPOSIT_CONTRACT, IBS.ACCOUNT_CATEGORY_TYPE, DWMAIN.DARHDOC_DBT@DW2_USERS; package L_DATE and L_MIG_DATE. See [Dependency register](dependencies.md).

**Errors:** No local handler; implicit date-conversion, SQL and remote-link errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-payment-collection-and-legacy-ibs)

---

<a id="domain-overdraft-and-portfolio-lookup"></a>
## Overdraft and portfolio lookup

<a id="change-ov-status"></a>
#### change_ov_status

**Type:** Procedure

**Description**

Requests the shared overdraft-account service to process the specified customer in CLOSE_LOAN mode. It is a narrow validation/delegation wrapper, not a direct implementation of account restoration or loan closure.

##### 1. Validate the customer selector

If P_CUST_NO IS NULL, invoke RAISE_APPLICATION_ERROR(-20001,'Musteri nomresi bos ola bilmez'). The message indicates that the customer number cannot be empty. No additional positive-number, customer-existence or overdraft-eligibility validation is performed locally.

##### 2. Delegate the operation

For any non-NULL customer number, call GAIA.LOAN_API.CREATE_OVERDRAFTS with P_CUSTOMER = P_CUST_NO and P_OPER_TYPE = CLOSE_LOAN. All other delegated arguments use their declared defaults. This wrapper does not inspect a returned status or select a specific loan/document.

See [LOAN_API.create_overdrafts](../loan-api/api-reference.md#create-overdrafts) for its separately documented selection, reconciliation, card linkage and transaction behavior. CLOSE_LOAN selects that service's reconciliation path; it does not establish that every overdraft belonging to the customer is closed by this call.

##### 3. Inactive historical implementation

The Body also contains a commented-out CHANGE_OVERDRAFT_ACC_STATUS procedure (lines 9619–9718) and its declaration is commented out in the Specification. Its OPEN/CLOSE account updates are not part of the current executable implementation of CHANGE_OV_STATUS and are not counted as an active public/private method.

##### 4. Transaction ownership

No direct DML, journal call, COMMIT, ROLLBACK or local exception handler in the wrapper. Shared CREATE_OVERDRAFTS has its own conditional commit behavior; do not assume that a caller rollback can undo every delegated effect. Actual eligibility and successful processing require the shared service and target data. A non-NULL customer identifier by itself does not guarantee an affected loan.

**Source reference:** current Body lines 9619–9727 (active wrapper 9719–9727); Specification lines 37–38.

**Signature**

```sql
procedure change_ov_status(p_cust_no in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_cust_no` | IN | Required non-NULL customer identifier forwarded to LOAN_API.CREATE_OVERDRAFTS in CLOSE_LOAN mode |

**Dependencies:** [GAIA.LOAN_API.create_overdrafts](../loan-api/api-reference.md#create-overdrafts). See [Dependency register](dependencies.md).

**Errors:** NULL customer invokes -20001; delegated errors propagate without local handling. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdraft-and-portfolio-lookup)

<a id="is-guaarantee"></a>
#### is_guaarantee

**Type:** Function

**Description**

Classifies a uniquely matching loan-portfolio row according to the literal loan type QN. The original public spelling IS_GUAARANTEE is preserved.

##### 1. Identify the loan

Query LOAN_PORTFOLIO using DOC_NO = P_DOC_NO. SELECT INTO requires exactly one matching row. No additional filter for active loan, customer, product, maturity, balance or collateral state is present. NULL document input is not a wildcard.

##### 2. Interpret the loan type

| LOAN_TYPE of the matched row | Result |
|---|---:|
| QN | 1 |
| Any other value, including NULL | 0 |

The function does not inspect the underlying guarantee agreement, collateral relations or external guarantee records. Its numeric result is solely the portfolio-type classification.

##### 3. Lookup and transaction boundaries

An absent row raises NO_DATA_FOUND; multiple matching rows raise TOO_MANY_ROWS, even if all project the same number. No local exception handler, DML, COMMIT or ROLLBACK. The result 0 therefore means a matched non-QN row, not necessarily a missing loan.

For example, a single matched QN row returns 1; a single KR row returns 0. No physical view definition or Oracle runtime verification was supplied.

**Source reference:** current Body lines 9460–9473; Specification line 9.

**Signature**

```sql
function is_guaarantee(p_doc_no in varchar2) return number;
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Exact loan document identifier; requires one matching LOAN_PORTFOLIO row |

**Returns:** NUMBER: 1 for matched QN type, 0 for all other matched types.

**Dependencies:** LOAN_PORTFOLIO. See [Dependency register](dependencies.md).


**Errors:** NO_DATA_FOUND, TOO_MANY_ROWS and other query errors propagate. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-overdraft-and-portfolio-lookup)

---
[← Back to Overview](README.md)
