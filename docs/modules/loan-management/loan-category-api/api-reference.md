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

Processes pending court-decision rows and prepares loan debt corrections, accounting entries and category-related operations. The implementation has decision-type and product-specific paths; it is not a universal write-off formula.

**Review status:** All nine planned business-rule segments documented against the current supplied package; synchronization and independent source verification pending. The final product exclusions, posting, STOP_INT, tranche/standard plan application, history and process-status paths are described in sections 32–40. No Oracle execution was performed.

##### 1. Batch identity and pending decision selection

Resolve the COURT_DECISION transaction caller during local declaration initialization. Allocate L_PTX_FID through TRN_BROKER.GET_ID once per invocation, before the decision cursor. This newly allocated processing FID is distinct from the input P_TXFID, which selects the uploaded decision batch.

Call GNI_UTILITY.DELETE_BATCH_ERROR with package-level L_DATE, operation COURT_DECISION, P_BRANCH_NO = P_TXFID and NULL object ID. The argument named branch number receives the input batch FID, not a loan branch number. Package L_DATE is initialized at package instantiation; the routine does not refresh it here.

Select GAIA.LOAN_COURT_DECISION_LIST rows satisfying:
- PROCESS_STATUS = N.
- CONTRACT_NO = NVL(P_CONTRACT_NO,CONTRACT_NO).
- TX_FID = P_TXFID.

NULL contract input permits all qualifying non-NULL contract numbers in the batch. NULL batch FID is not a wildcard. There is no ORDER BY, DISTINCT or explicit row lock in the cursor. No selected decision is required for the initial FID allocation and batch-error cleanup to occur.

For each selected record clear LOAN_API additional data, delete the local journal collection elements, copy DECISION_NO to L_DECISION and set L_ST_CNT = 0. These explicit per-row resets do not establish that every procedure-local scalar is reset between decisions.

##### 2. Preliminary validation and loan lookup

Compare NVL(MAIN_AMOUNT,0) + NVL(INT_AMOUNT,0) + NVL(PEN_AMOUNT,0) + NVL(LEGAL_EXPEND,0) against TOTAL_DEBT. On inequality, update SS_KRD22060_0_LOG.OP_STATUS for the decision's TX_FID and CONTRACT_NO with a component-total mismatch message. The adjacent RAISE_APPLICATION_ERROR is commented out. No RETURN or CONTINUE follows the update; execution proceeds into the lookups. A NULL TOTAL_DEBT does not satisfy an ordinary SQL/PLSQL inequality comparison.

Resolve exactly one record at each lookup:
| Object | Lookup predicate / fields |
|---|---|
| KRD_TEKLIF_DETAY | MUKAVELE_NO = decision CONTRACT_NO; full contract record |
| LOAN_ACCOUNTS | LOAN_DOC_NO = contract SENED_NO; full balance/account record |
| KRD_TESIS | SENED_NO = contract SENED_NO; payment branch, customer and subaccount |

These SELECT INTO statements have no local no-row or duplicate-row fallback. The payment-account coordinates may differ from the loan's customer and branch; the standard principal-correction entries below use those separately retrieved coordinates.

##### 3. Currency and counter-account resolution

Obtain L_CCY_RATE through GLBL_CCY.GET_CUR_RATE using contract DOVIZ_KOD_LP. Resolve the currency token through this exact CASE mapping:

| Currency ID | Token |
|---:|---|
| 1 | AZN |
| 2 | USD |
| 4 | RUB |
| 21 | EUR |
| Other / NULL | N/A |

Select SP_ACCOUNT_PR.ACCOUNT_NO by ACCKEY LIKE 'COUNTER_FOR_%' concatenated with the token and '%_ACC'. The underscores are unescaped LIKE wildcards, not necessarily literal underscores. The SELECT requires one row. Its WHEN OTHERS updates the upload log to ERR by batch and contract; the adjacent exception raise is commented out. It does not explicitly reset the counter-account variable or stop processing. A valid counter value is therefore not established solely by passing this block.

The reviewed path has no independent nonzero/positive FX-rate validation. Later division by L_CCY_RATE can fail or yield NULL depending on its value.

##### 4. Open-loan gate and ED entry

Only inside KDATE IS NULL does the reviewed path call LOAN_API.TABLE_LOG_OPERATION for table LOAN_CATEGORY, mode LOGGING, using the newly allocated L_PTX_FID and current document.

The following accounting branch requires URUN_KOD NOT IN (50039,50040), and its first decision path is PR_TYPE = ED. A NULL product or decision type does not satisfy these exact predicates. The alternative product, closed-loan and DD paths are described in sections 21–39; do not interpret the initial gate as a return from the entire procedure.

##### 5. ED: post-decision payment history

Call [get_pymt_info_from_ibs](#get-pymt-info-from-ibs) with the decision contract and DECISION_DATE. Receive the four classified signed legacy amounts for the interval beginning at the decision date and ending before the migration cutoff. The legacy accessor owns the account-category mapping and remote-history join semantics.

Query LOAN_OPERATION_HISTORY for the current document and OPER_TYPE in WOFF_PAYMENT, AUTO_PAYMENT, PAYMENT, LP_PAYMENT, with TRN_DATE >= DECISION_DATE. This GNI query has no explicit migration lower bound, current-date upper bound, EOD/SOD or transaction-state filter. It returns four sums, using NVL on each source field:

| Component | History amount columns |
|---|---|
| MAIN | MAIN_AMOUNT, OVD_MAIN_AMOUNT, NPL_MAIN_AMOUNT, NPL_OVD_MAIN_AMOUNT |
| INT | INT_AMOUNT, INT_TRS_AMOUNT, OVD_INT_AMOUNT, NPL_INT_AMOUNT, NPL_OVD_INT_AMOUNT, OVD_CALC_INT_AMOUNT, NPL_OVD_CALC_INT_AMOUNT |
| PEN | PEN_MAIN_AMOUNT, PEN_INT_AMOUNT, NPL_PEN_MAIN_AMOUNT, NPL_PEN_INT_AMOUNT |
| LEGAL | LP_MAIN_AMOUNT, NPL_LP_MAIN_AMOUNT |

The aggregate has no GROUP BY: no matching rows normally produce NULL totals rather than NO_DATA_FOUND. The inner NO_DATA_FOUND handler does nothing. Other exceptions update the upload log with a historical-data check message; the adjacent raise is commented out. The code does not explicitly assign zero to the four locals in that exception handler, and successful fresh totals are not established on a failed lookup.

##### 6. ED: reduce the declared total

Assign the cursor record's TOTAL_DEBT to the following expression (let I and G denote the four IBS and GNI totals, and r the loan currency rate):

`MAX(TOTAL_DEBT - (NVL(I_MAIN,0) + NVL(I_INT,0) + NVL(I_PEN,0) + NVL(I_LEGAL,0) + ABS(NVL(G_MAIN,0)) + ABS(NVL(G_INT,0)) + ABS(NVL(G_PEN,0)) + ABS(NVL(G_LEGAL,0)/r)), 0)`

The actual function is Oracle GREATEST, not an aggregate MAX. IBS components retain their signs, while the GNI components are individually absolutized after aggregation. Only the GNI legal component is divided by the loan currency rate here. There is no independent currency conversion of the IBS components or normalization of TOTAL_DEBT itself. NULL operands may produce NULL and a zero rate may raise a division error.

This assignment changes the loop record in memory; it is not a direct UPDATE of the decision table. It does not reduce each of the four declared components at this point.

Example: assume an original debt 1,000, total signed legacy payments 100, GNI principal -50, GNI interest -20, GNI penalty zero, GNI legal -34 and rate 1.7. The initial ED adjusted total is 810. The example is hypothetical and does not include any additional special-product correction.

##### 7. ED: build current exposure and distinguish product paths

Set L_PACKNUMBER to 321. Build L_LOAN_AMOUNT as ABS of the signed sum of the following NVL-normalized account balances from the previously fetched LOAN_ACCOUNTS record:

| Group | Included columns |
|---|---|
| Normal principal | MAIN_AMOUNT, MAIN_TRS_AMOUNT, OVD_MAIN_AMOUNT |
| Normal interest | INT_AMOUNT, INT_TRS_AMOUNT, OVD_INT_AMOUNT, OVD_CALC_INT_AMOUNT, OVD_INT_TOP_AMOUNT, FROZEN_INT_AMOUNT |
| Normal penalties | PEN_MAIN_AMOUNT, PEN_INT_AMOUNT, FROZEN_PEN_INT_AMOUNT |
| NPL principal | NPL_MAIN_AMOUNT, NPL_OVD_MAIN_AMOUNT |
| NPL interest | NPL_INT_AMOUNT, NPL_OVD_INT_AMOUNT, NPL_OVD_CALC_INT_AMOUNT, NPL_FROZEN_INT_AMOUNT |
| NPL penalties | NPL_PEN_MAIN_AMOUNT, NPL_PEN_INT_AMOUNT, NPL_FROZEN_PEN_INT_AMOUNT |
| Legal expense | LP_MAIN_AMOUNT and NPL_LP_MAIN_AMOUNT, each converted separately using ROUND(amount/r,2) when nonzero |

The absolute value surrounds the complete signed sum, not each individual bucket. The legal amounts are converted before summing. Partner legal-part principal is handled later in entry preparation but is not explicitly included in this exposure expression.

Resolve GNI product codes for IBS codes 1, 30 and 45 through OAPI_CORE.GETGNIPRODUCTCODE with product type KRD. The standard branch is taken when URUN_KOD is not in the three resolved codes (each NULL normalized to 0). The alternative branch starting at Body line 1700 handles the mapped products and is detailed in sections 12–19. The actual deployed mapped product IDs require configuration verification.

##### 8. Standard ED: establish correction difference

If L_LOAN_AMOUNT > adjusted TOTAL_DEBT, initialize L_DIFF = L_LOAN_AMOUNT - TOTAL_DEBT and process the following ordered accounting groups. Otherwise update SS_KRD22060_0_LOG.OP_STATUS by input batch and decision contract with the message that the supplied amount exceeds the balance. Equality also enters this ELSE branch; a NULL comparison does not enter the correction branch. This is a log update, not an explicit exception or return.

The following table is the active execution order, not a configured repayment priority. All entries are accumulated in L_ACC_TAB for later processing.

| Order | Balance / correction group | Debit source | Credit destination | Body lines |
|---:|---|---|---|---|
| 1 | NPL_LP_PART_MAIN | Customer partner payment coordinate | NPL_LP_PART_MAIN_ACC | 371–435 |
| 2 | LP_MAIN, when declared legal expense is zero | Dedicated legal-expense counter | LP_MAIN_ACC | 438–468 |
| 3 | NPL_LP_MAIN, when declared legal expense is zero | Currency counter (local subaccount) | NPL_LP_MAIN_ACC | 470–500 |
| 4 | NPL_PEN_INT | Currency counter | NPL_PEN_INT_ACC | 502–568 |
| 5 | NPL_PEN_MAIN | Currency counter | NPL_PEN_MAIN_ACC | 570–636 |
| 6 | PEN_MAIN | Matrix OVD_MAIN / PEN_MAIN_INCOME | PEN_MAIN_ACC | 638–709 |
| 7 | NPL_OVD_CALC_INT | Currency counter | NPL_OVD_CALC_INT_ACC | 711–777 |
| 8 | NPL_OVD_INT | Currency counter | NPL_OVD_INT_ACC | 779–846 |
| 9 | NPL_INT | Currency counter | NPL_INT_ACC | 848–914 |
| 10 | NPL_OVD_MAIN | Currency counter | NPL_OVD_MAIN_ACC | 916–982 |
| 11 | NPL_MAIN | Currency counter | NPL_MAIN_ACC | 984–1049 |
| 12 | OVD_CALC_INT | Matrix OVD_MAIN / INT_INCOME | OVD_CALC_INT_ACC | 1051–1121 |
| 13 | OVD_INT | Matrix OVD_MAIN / INT_INCOME | OVD_INT_ACC | 1123–1191 |
| 14 | INT_TRS | Matrix OVD_MAIN / INT_INCOME | INT_TRS_ACC | 1193–1261 |
| 15 | INT | Matrix MAIN / INT_INCOME | INT_ACC | 1263–1331 |
| 16 | OVD_MAIN | Three-entry payment-account bridge | OVD_MAIN_ACC (bridge second entry) | 1333–1510 |
| 17 | MAIN | Three-entry payment-account bridge | MAIN_ACC (bridge second entry) | 1512–1689 |

For ordinary groups 4–15 and principal groups 16–17, each nonzero balance B is processed using two branches: when L_DIFF > ABS(B), use ABS(B) and subtract it from L_DIFF; otherwise when L_DIFF <= ABS(B) and L_DIFF != 0, use ABS(L_DIFF) and set L_DIFF to zero. Equality uses the second branch. There is no uniform positive-difference guard: a negative difference from an earlier exceptional adjustment can enter that second branch. Do not simplify the entire algorithm to LEAST of two nonnegative values.

##### 9. Standard ED: partner and legal-expense exceptions

The partner-part balance branch checks NPL_LP_PART_MAIN_AMOUNT != 0. Its full-amount predicate compares L_DIFF to ABS(NON_CUST_PYMT_AMOUNT), not to ABS(NPL_LP_PART_MAIN_AMOUNT). It uses NPL_LP_PART_PYMT_ACC for the debit subaccount and the signed partner-part principal amount for both sides, with local amounts multiplied by the loan rate. It reduces the difference by the absolute partner-part principal amount.

The partial branch checks the absolute partner-part principal amount instead, uses ABS(L_DIFF), but assigns NPL_LP_PART_PYMT_AMOUNT (an amount-named field) to DR_ACCOUNT_SUB rather than the payment-account field used by the full branch. It then sets L_DIFF to zero. These field choices are observed source behavior and require target-data validation.

The LP_MAIN and NPL_LP_MAIN blocks each require a nonzero balance and NVL(decision LEGAL_EXPEND,0) = 0. They stage the entire absolute balance regardless of the remaining difference. Both transaction and local amount fields are the same absolute legal amount; the difference is reduced by ABS(legal amount / loan rate) without a final zero clamp or rounding. Normal legal principal debits a dedicated fixed legal counter (internal account coordinates are omitted from this public documentation); NPL legal principal debits the resolved counter in the loan branch. Both use the local-currency subaccount convention in the reviewed code.

##### 10. Standard ED: ordinary interest, penalty and NPL entries

For the single-entry groups, credit the loan customer account/subaccount in the loan branch. Debit either the resolved currency counter or the GL account returned by LOAN_API.GET_GL_ACC_FROM_MATRIX with the base and income type listed above. The counter/income subaccount uses 9000 + loan currency ID. For these groups, both transaction amounts equal the selected absolute amount and both local amounts are the selected amount multiplied by L_CCY_RATE (no explicit ROUND in the assignments).

Debit/credit segmentation fields are explicitly NULL; the description identifies court-decision debt correction and appends contract number and decision comments. Each constructed pair is appended to the journal collection. No separate posting is performed inside the reviewed branch.

##### 11. Standard ED: normal principal payment bridge

For OVD_MAIN and MAIN, each selected correction amount A produces three accounting records rather than a single direct principal write-off:

| Entry | Debit | Credit |
|---:|---|---|
| 1 | Loan customer's INT_ACC | Facility payment account (separate branch/customer/subaccount) |
| 2 | Facility payment account | Loan customer's OVD_MAIN_ACC or MAIN_ACC |
| 3 | Matrix INT_INCOME (base OVD_MAIN or MAIN respectively) | Loan customer's INT_ACC |

Each pair uses transaction amount A on both sides and local amount A × L_CCY_RATE. The income debit subaccount is 9000 + currency ID. The difference is reduced once per principal group, not once per each of the three records. These entries bridge payment and interest coordinates in the collection; actual posting and loan plan effects belong to later common processing.

Example: assuming a remaining difference 70, OVD_MAIN balance magnitude 50 and MAIN balance magnitude 100, the overdue principal group stages three pairs of 50 and leaves difference 20. The regular principal group stages three pairs of 20 and sets the difference to zero. The sum of the gross journal-pair amounts is not the principal correction amount.

The reviewed range contains no final assertion that the difference is zero or that the sum of staged corrections reconciles to the adjusted debt. Several exposure buckets have no corresponding separate standard correction group in this range (for example FROZEN_INT_AMOUNT and MAIN_TRS_AMOUNT). The subsequent posting and control stages are documented in sections 33–39.

##### 12. Commercial ED: product scope and second debt adjustment

The ELSE branch at line 1700 applies when the preceding NOT IN condition for the three mapped IBS product codes is not TRUE. The source comment identifies these as commercial products; actual product identities depend on OAPI_CORE mapping. NULL product-code behavior is also subject to the enclosing product gate described earlier.

Reset L_DIFF to NULL. Reassign the already adjusted cursor TOTAL_DEBT as GREATEST(TOTAL_DEBT - SUM_OF_PAYMENTS,0), where SUM_OF_PAYMENTS is the sum of NVL-normalized IBS MAIN/INT/PEN and GNI MAIN/INT/PEN totals. This is a second reduction of the previously modified total from section 6, not a recalculation from the original upload total. The GNI values here retain their signs (no ABS), and neither legacy nor GNI legal payments are included in this second total reduction.

Separately correct the four declared components using signed historical values. Define P(X) = NVL(IBS_X,0) + NVL(GNI_X,0).

1. LEGAL_EXPEND = GREATEST(NVL(LEGAL_EXPEND,0) - P(LEGAL),0).
2. If PEN_AMOUNT < P(PEN), add PEN_AMOUNT - P(PEN) to INT_AMOUNT; then PEN_AMOUNT = GREATEST(PEN_AMOUNT - P(PEN),0).
3. If the resulting INT_AMOUNT < P(INT), add INT_AMOUNT - P(INT) to MAIN_AMOUNT; then INT_AMOUNT = GREATEST(INT_AMOUNT - P(INT),0).
4. MAIN_AMOUNT = GREATEST(MAIN_AMOUNT - P(MAIN),0).

Penalty overpayment is thus carried into interest and interest overpayment into principal; legal overpayment does not carry into another component. Unlike legal expense, the original principal, interest and penalty fields are not NVL-normalized in these expressions. The legal component here is not divided by the currency rate. The cursor assignments are in-memory, not decision-table DML. No assertion reconciles the four modified components to the modified total.

Illustration: assume the input penalty is 20, interest 100, principal 500 and signed combined historical payments are penalty 30, interest 25, principal 40. Penalty becomes 0, interest becomes 65, principal becomes 460. This component example assumes non-NULL fields and does not imply that their sum equals the twice-adjusted total.

Source: Body 1700–1741.

##### 13. Commercial ED: component balances and decision tree

Set L_TOTAL_BALANCE = the earlier calculated L_LOAN_AMOUNT. Independently compute the absolute value of each complete NVL-normalized signed sum:

| Component balance | Included fields |
|---|---|
| MAIN | NPL_MAIN_AMOUNT, NPL_OVD_MAIN_AMOUNT, OVD_MAIN_AMOUNT, MAIN_AMOUNT |
| LEGAL | LP_MAIN_AMOUNT, NPL_LP_MAIN_AMOUNT (no FX conversion here) |
| INT | NPL_INT_AMOUNT, NPL_OVD_INT_AMOUNT, NPL_OVD_CALC_INT_AMOUNT, OVD_INT_AMOUNT, INT_AMOUNT, INT_TRS_AMOUNT, OVD_CALC_INT_AMOUNT |
| PEN | NPL_PEN_INT_AMOUNT, NPL_PEN_MAIN_AMOUNT, PEN_INT_AMOUNT, PEN_MAIN_AMOUNT |

The component scopes and legal currency treatment differ from L_LOAN_AMOUNT in section 7. Frozen balances, regular principal transit and other buckets included in L_LOAN_AMOUNT do not all appear in these component formulas.

Only when modified TOTAL_DEBT < L_TOTAL_BALANCE, assign D = L_TOTAL_DIFF = L_TOTAL_BALANCE - TOTAL_DEBT and enter correction logic. The following mutually exclusive branches are active:

| Path | Exact selection | Main action |
|---|---|---|
| A | Declared MAIN equals L_MAIN_AMOUNT_BALANCE; NVL(LEGAL_EXPEND,0) equals L_LEGAL_EXPEND_BALANCE; and INT or PEN declared amount is below its balance | Correct component differences, interest then penalty |
| B1 | Not A; D > L_INT_BALANCE + L_PEN_BALANCE | Stage full selected interest balances, then full selected penalty balances |
| B2 | Not A or B1; GREATEST(L_INT_BALANCE - INT_AMOUNT,0) + GREATEST(L_PEN_BALANCE - PEN_AMOUNT,0) < D | Apply D directly in penalty-first, then interest order |
| B3 | Remaining ELSE within nonstandard branch | Reserve from full interest balance first, then full penalty balance if D remains positive |

The last three paths constitute the source's nonstandard commercial scenario, not a product-independent allocation engine. NULL comparisons can prevent entry into a predicate; equality to the B1 or B2 threshold falls through rather than selecting that path. If modified total is not strictly less than total balance, the commercial correction block is skipped; the common ED category insertion still follows.

Source: Body 1745–1798, 2314–2322, 2545–2559, 2943–2947, 3697–3706, 4227–4234.

##### 14. Commercial ED path A: matching principal and legal components

When declared principal and legal expense match the corresponding component balances, correct interest and penalties separately, in that order. Interest requires declared INT_AMOUNT < L_INT_BALANCE and the nested nonzero/NVL comparison. Set L_DIFF = LEAST(L_INT_BALANCE - INT_AMOUNT,D), then immediately deduct this reserved amount from D. Penalty uses the corresponding PEN expression after the interest block.

Within each reserved budget, the single-entry correction groups are:

| Interest order | Penalty order |
|---|---|
| NPL_OVD_CALC_INT | NPL_PEN_INT |
| NPL_OVD_INT | NPL_PEN_MAIN |
| NPL_INT | PEN_MAIN |
| OVD_CALC_INT | — |
| OVD_INT | — |
| INT_TRS | — |
| INT | — |

Require nonzero account balance and L_DIFF != 0 for these individual groups. If L_DIFF > ABS(balance), stage the absolute full balance and subtract it from L_DIFF. If L_DIFF < ABS(balance), stage ABS(L_DIFF) and set L_DIFF to zero. The second predicate uses strict less-than, not less-than-or-equal. Exact equality therefore neither stages the entry nor reduces L_DIFF. Since D was reduced before allocating the individual accounts, it is possible for the reserved budget and the actual staged adjustment to differ. There is no explicit return of unused L_DIFF to D.

An illustration with current interest 100, declared interest 60 and D = 50 reserves 40, leaving D = 10. If the first eligible interest bucket is exactly 40, that bucket's strict comparisons both fail. Subsequent buckets determine what is actually staged; a reservation of 40 alone is not proof of a 40 adjustment.

Source: Body 1779–2544.

##### 15. Commercial ED paths B1, B2 and B3: nonstandard correction

**B1 — full selected balances (2557–2942).** If D exceeds the combined interest and penalty component balances, check each component's nonzero aggregate. Stage every nonzero selected bucket at full absolute amount and subtract its absolute balance from D. Order: NPL_OVD_CALC_INT, NPL_OVD_INT, OVD_CALC_INT, NPL_INT, OVD_INT, INT_TRS, INT, then NPL_PEN_INT, NPL_PEN_MAIN, PEN_MAIN. The source does not cap individual amounts by D here. PEN_INT contributes to L_PEN_BALANCE but has no separate current-balance correction entry in this sequence.

**B2 — direct penalty-first adjustment (2943–3696).** If the sum of positive declared-component differences is strictly below D (and B1 was not selected), allocate against D directly. Order: NPL_PEN_INT, NPL_PEN_MAIN, PEN_MAIN, NPL_OVD_CALC_INT, NPL_OVD_INT, NPL_INT, OVD_CALC_INT, OVD_INT, INT_TRS, INT. Most groups require nonzero balance and D != 0, but the initial NPL_PEN_INT and NPL_OVD_CALC_INT outer conditions only test nonzero balance. The strict full/partial comparisons are D > ABS(balance) and D < ABS(balance); exact equality does not stage an entry. A partial branch lacking a nonzero guard may stage zero after the preceding groups have exhausted D.

**B3 — component reservation (3697–4461).** When neither earlier nonstandard condition is selected, interest requires nonzero interest balance and NVL(declared interest,0) below it. Reserve L_DIFF = LEAST(L_INT_BALANCE,D), not LEAST(L_INT_BALANCE - INT_AMOUNT,D), and subtract the reservation from D before staging. Allocate the seven interest buckets in the same order as A. Then, if penalty balance is nonzero, NVL(declared penalty,0) is below its balance and D > 0, reserve LEAST(L_PEN_BALANCE,D), subtract it and allocate the three penalty buckets in A order. The first NPL_OVD_CALC_INT outer condition lacks an explicit L_DIFF != 0 test; the other selected buckets generally include it. Again, the individual full/partial comparisons are strict and the reserved amount is not independently reconciled to the staged entries.

##### 16. Commercial ED: current interest and penalty journal mapping

The reviewed A/B paths stage one pair per selected account adjustment. Credit the loan customer subaccount in the loan branch. Debit the currency counter or income account in that branch, with subaccount 9000 + currency ID. Both transaction amounts are the selected absolute adjustment and both local amounts equal that amount multiplied by L_CCY_RATE. Segment fields are NULL and the description carries court-decision context.

| Credit group | Debit account selection |
|---|---|
| NPL_OVD_CALC_INT, NPL_OVD_INT, NPL_INT, NPL_PEN_INT, NPL_PEN_MAIN | Resolved currency counter |
| OVD_CALC_INT, OVD_INT | GL matrix OVD_MAIN / INT_INCOME |
| INT_TRS | GL matrix MAIN / INT_INCOME in A; OVD_MAIN / INT_INCOME in B1, B2 and B3 |
| INT | GL matrix MAIN / INT_INCOME |
| PEN_MAIN | GL matrix OVD_MAIN / PEN_MAIN_INCOME |

Important source exception: the partial INT_TRS correction in path A assigns L_LOAN_ACC.INT_TRS_AMOUNT to CR_ACCOUNT_SUB, whereas its full branch uses INT_TRS_ACC (Body 2164–2235, particularly the partial entry at 2203 onward). This is a literal field choice, not a verified valid account number. The other reviewed paths use INT_TRS_ACC.

##### 17. Commercial ED: recover historical interest and penalty payments

The remaining-difference recovery (4464–5928) is inside the nonstandard B path, after its current-balance correction. Path A does not enter this recovery block. Enter only when D > 0. Iterate LOAN_ACCOUNTS rows by document, then query LOAN_OPERATION_HISTORY from the contract's SOZLESME_TAR onward, with no explicit end-date limit. The aggregate CASE includes AUTO_PAYMENT, PAYMENT, CLOSE and WOFF_PAYMENT (not LP_PAYMENT); all other operation types contribute zero.

| Historical variable | Sum of per-row absolute NVL-normalized fields |
|---|---|
| INT_PAID | INT_AMOUNT, INT_TRS_AMOUNT, NPL_INT_AMOUNT |
| OVD_INT_PAID | OVD_INT_AMOUNT, NPL_OVD_INT_AMOUNT |
| OVD_CALC_INT_PAYED | OVD_CALC_INT_AMOUNT, NPL_OVD_CALC_INT_AMOUNT |
| PEN_MAIN_PEYED | PEN_MAIN_AMOUNT, NPL_PEN_MAIN_AMOUNT |
| PEN_INT_PAYED | PEN_INT_AMOUNT, NPL_PEN_INT_AMOUNT |

These are absolute values before aggregation, unlike the initial ED post-decision aggregate. Empty history returns NULL sums. The sum of the five locals is compared directly with D, without NVL around each variable in the predicate. If that sum is less than D, the procedure considers legacy history.

For a contract starting before local L_MIG_DATE (8 November 2025), iterate CS_ACCOUNT rows for the document with ACC_TYPE in INT, OVD_INT, PEN_MAIN, PEN_INT, OVD_CALC_INT, NPL_OVD_CALC_INT. The CASE projections expose ORJ_ACCOUNT for the five ordinary categories; NPL_OVD_CALC_INT is admitted by the WHERE clause but does not populate the OVD_CALC_INT projection. For each non-NULL projected account call IBS.GET_CRD_PERC_ACCOUNTING_SUM with NULL debit account, original credit account, contract start and migration date. The delegate owns end-date semantics. The returned local for each category is assigned, not accumulated across multiple matching original accounts; there is no explicit row order or per-contract zero reset of all these locals before the loop.

Within the historical-sum-less-than-D branch, after the optional pre-migration lookup, add NVL of the five IBS locals to NVL of their corresponding GNI history variables. This addition is not conditional on a successful new lookup for each account. If the aggregate predicate is NULL, that entire addition branch is skipped.

Source: Body 4464–4673.

##### 18. Commercial ED: historical payment refund mapping

Process nonzero historical paid amounts in this order: PEN_INT, PEN_MAIN, OVD_CALC_INT, OVD_INT, INT. Each requires D != 0. If the historical amount H < D, stage H, reduce D by H and set L_EXPENCE = H; otherwise stage D, set L_EXPENCE = D and set D to zero. This IF/ELSE includes equality in its full-remaining branch, unlike the strict current-balance comparisons. No ABS or positive-value guard is applied to H or the selected amount here.

For each selected amount stage:
- Debit the ordinary loan customer account subaccount corresponding to the paid group; credit the separately resolved facility payment account.
- If NVL(L_EXPENCE,0) != 0, debit the corresponding income matrix account and credit that same ordinary loan subaccount.

| Refund group | Income matrix (base / type) |
|---|---|
| PEN_INT | OVD_MAIN / PEN_INT_INCOME |
| PEN_MAIN | OVD_MAIN / PEN_MAIN_INCOME |
| OVD_CALC_INT, OVD_INT | OVD_MAIN / INT_INCOME |
| INT | MAIN / INT_INCOME |

The debit/credit transaction amounts in both records equal the selected signed amount; local amount fields are NULL rather than explicitly rate-converted. Income subaccounts use 9000 + currency ID. The historical NPL components are included in the sums, but these refund records use the ordinary account fields.

Example: if D = 40 and qualifying historical PEN_INT payments are 25, stage two pairs of 25 and leave D = 15; if qualifying PEN_MAIN payments are 15, stage two pairs of 15 and set D to zero. These are illustrative staged accounting records, not proof of posting or repayment allocation.

Source: Body 4674–5153.

##### 19. Commercial ED: residual principal and legal corrections

After the refund loop, the same nonstandard remaining-difference block considers the six groups below in order:

| Order | Target | Staged pattern |
|---:|---|---|
| 1 | NPL_OVD_MAIN | Currency counter to loan NPL_OVD_MAIN_ACC |
| 2 | NPL_MAIN | Currency counter to loan NPL_MAIN_ACC |
| 3 | OVD_MAIN | Three-entry principal bridge, matrix OVD_MAIN / INT_INCOME |
| 4 | MAIN | Three-entry principal bridge, matrix MAIN / INT_INCOME |
| 5 | NPL_LP_MAIN | Currency counter to loan NPL_LP_MAIN_ACC |
| 6 | LP_MAIN | Three-entry bridge with LP_MAIN_ACC as destination and MAIN / INT_INCOME |

The three-entry bridge is the same pattern described in section 11: INT_ACC to facility payment account, payment account to target, income to INT_ACC. Each group requires a nonzero balance; full/partial comparison is strictly greater/less than the absolute balance. Most partial branches explicitly require D != 0; NPL_OVD_MAIN does not. D is reduced once per group by the absolute full balance or set to zero after the partial branch. Exact equality again skips both amount branches. There is no repeated D > 0 gate between these six groups beyond their own predicates.

For NPL_LP_MAIN the full branch uses the signed stored amount (not ABS) for debit/credit and its rate-multiplied local amounts, but subtracts ABS(balance) from D. Its partial branch uses ABS(D). For LP_MAIN the full and partial branches use the ordinary bridge amounts and loan FX rate; they do not replicate the standard ED special legal-account treatment in section 9. No universal currency conversion across all legal-balance calculations should be inferred.

No final explicit assertion that D is zero occurs at the end of this reviewed commercial branch. The later common posting and validation stages are documented in sections 33–39.

Source: Body 5156–5932.

##### 20. ED common category registration

After either the standard or commercial ED product branch, count open LOAN_CATEGORY records for the document with CATEGORY_CODE = 743, CATEGORY_SUB_CODE = 2 and CATEGORY_END_DATE IS NULL. If the count is zero, insert category 743/2 with the allocated processing FID, DECISION_DATE as CATEGORY_BEGIN_DATE, NULL FK_ID and end date, current user from GLBL_FWK.GET_USER_NAME, and the decision number. If an open matching row exists, no category mutation is performed by this block. The older end-dating UPDATE is commented out.

This registration is not gated on a positive journal collection count or proof of successful correction; it follows the ED branch within the earlier open-loan and product gates. It has no explicit COMMIT in the reviewed segment. The DD branch begins at line 5975 and is detailed in sections 21–31.

Source: Body 5933–5974.

##### 21. DD: identify a previously processed execution decision

When PR_TYPE = DD in the open-loan, non-excluded-product branch, set L_PACKNUMBER = 322. Look up PROCESS_TXFID from LOAN_COURT_DECISION_LIST for the same contract, PR_TYPE = ED, PROCESS_STATUS = Y and non-NULL EXECUTE_DATE strictly greater than the current DEATH_DATE. This compares the ED execution date, not the ED decision date. It is a scalar SELECT INTO, not a latest-decision query; multiple matching ED rows do not resolve to the most recent one.

NO_DATA_FOUND is swallowed without an explicit assignment to L_CTRL_FID. Other exceptions set the upload log OP_STATUS to ERR for the current input batch/contract; the adjacent raise is commented out. No reset of L_CTRL_FID appears at the start of each decision. A successful lookup is therefore not guaranteed after a handled exception.

When NVL(L_CTRL_FID,0) != 0, read GL_JOURNAL_LINES with TX_FID = L_CTRL_FID and JE_STATUS = P. LEFT JOIN CS_ACCOUNT by customer/account-subaccount; the WHERE predicate on ACC_TYPE restricts the result to matching interest and penalty account types. The query uses NVL(ENTERED_CR,0), not net debit/credit, and does not independently scope the joined accounts by loan document or branch.

| Matched account type | Assigned prior-write-off variable |
|---|---|
| INT or INT_TRS | L_INT_WRITTEN_OFF (shared variable) |
| OVD_INT | L_OVD_INT_WRITTEN_OFF |
| NPL_INT | L_NPL_INT_WRITTEN_OFF |
| NPL_OVD_INT | L_NPL_OVD_INT_WRITTEN_OFF |
| PEN_MAIN / PEN_INT | Corresponding ordinary penalty write-off variable |
| NPL_PEN_MAIN / NPL_PEN_INT | Corresponding NPL penalty write-off variable |
| OVD_CALC_INT / NPL_OVD_CALC_INT | L_OVD_CALC_INT_WOFF / L_NPL_OVD_CALC_INT_WOFF |

Each matched row overwrites its variable; no SUM, ORDER BY or per-decision clearing of these variables is visible in the entry/reset section. Multiple journal rows for one type, or both INT and INT_TRS, need not produce an aggregate of all prior credits. This is a source-level observation requiring data and runtime verification.

Source: Body 5975–6063.

##### 22. DD: post-death GNI calculation and payment history

Iterate LOAN_ACCOUNTS rows for the document, projecting absolute NVL-normalized ordinary and NPL INT, OVD_INT, PEN_MAIN and PEN_INT balances, plus INT_TRS. Query LOAN_OPERATION_HISTORY by the same document, TRN_DATE >= DEATH_DATE and TRN_TYPE != D. NULL transaction type does not qualify under that predicate. There is no explicit upper date bound or migration cutoff in this GNI history query.

Define P as the operation set AUTO_PAYMENT, PAYMENT, CLOSE, WOFF_PAYMENT. Each history variable is a SUM of a CASE that returns zero for unrelated operations:

| Record field | Relevant operations | Per-row expression |
|---|---|---|
| INT_CALCULATED | INT_CALCULATION | Signed NVL(INT_AMOUNT,0) + NVL(OVD_INT_AMOUNT,0) |
| OVD_INT_CALC | INT_CALCULATION, OVERDUE | Signed OVD_CALC_INT_AMOUNT |
| TRS_INT_CALC | INT_CALCULATION, OVERDUE | Signed TRS_CALC_INT_AMOUNT |
| INT_OVERDUED | OVERDUE | ABS(NVL(INT_AMOUNT,0) + NVL(INT_TRS_AMOUNT,0)) |
| INT_PAID | P | ABS(INT_AMOUNT) + ABS(NPL_INT_AMOUNT) |
| OVD_INT_PAID | P | ABS(OVD_INT_AMOUNT) + ABS(NPL_OVD_INT_AMOUNT) + ABS(NPL_INT_TRS_AMOUNT) |
| OVD_CALC_INT_PAYED | P | ABS(OVD_CALC_INT_AMOUNT) |
| TRS_INT_PYMT | P | ABS(INT_TRS_AMOUNT) |
| TRS_CALC_INT_PAYMENT | P | ABS(TRS_CALC_INT_AMOUNT) |
| PEN_MAIN_CALC / PEN_INT_CALC | INT_CALCULATION | Signed corresponding ordinary penalty field |
| PEN_MAIN_PEYED / PEN_INT_PAYED | P | ABS of corresponding ordinary penalty field |
| L_MIG_INT_AMNT | MIGRATION_MAIN | Signed INT_AMOUNT |

All component fields in the expressions are NVL-normalized before addition or ABS. An empty history result produces NULL aggregates. The migration amount is loaded into the record but does not appear in the subsequent active DD total-calculation expression. The history scope differs from the initial ED query and the commercial refund query.

Source: Body 6064–6224.

##### 23. DD: pre-migration IBS history

The procedure-local L_MIG_DATE starts at 8 November 2025. If TO_DATE(DEATH_DATE,'DD.MM.YY') < L_MIG_DATE, decrement L_MIG_DATE by one day before reading historical accounts. This is a mutation of the procedure-local date, not a fixed expression for the end date of each individual lookup. The same local survives within the invocation across cursor iterations; repeated qualifying decisions can decrement the date again. If DEATH_DATE is already a DATE, the TO_DATE call introduces implicit date-to-character conversion and potential NLS dependence.

Select original account identifiers from CS_ACCOUNT for the document, limited to INT, OVD_INT, PEN_MAIN and PEN_INT. For each non-NULL projected original account, call IBS.GET_CRD_PERC_ACCOUNTING_SUM twice:

| Purpose | Debit selector | Credit selector |
|---|---|---|
| Calculated amount | Original account | NULL |
| Paid amount | NULL | Original account |

Pass DEATH_DATE as the beginning and the decremented local migration date as the end. Exact endpoint semantics are delegated. Each result is assigned directly to its corresponding L_*_CALC or L_*_PAYED variable; there is no accumulation across multiple accounts of the same category and no explicit per-decision zeroing of all such variables in the reviewed entry/reset code. No separate currency conversion is performed in these calls.

Source: Body 6225–6318.

##### 24. DD: compare previous ED credits with post-death calculations

Define W as the NVL-normalized sum of the ten write-off variables in section 21. Define C as the NVL-normalized sum of GNI INT_CALCULATED, OVD_INT_CALC, TRS_INT_CALC, PEN_MAIN_CALC, PEN_INT_CALC, plus the four IBS calculation variables (INT, OVD_INT, PEN_MAIN and PEN_INT). These are signed calculation amounts, not absolute individual balances.

| Predicate | Action |
|---|---|
| W > C | EXIT the LOAN_ACCOUNTS loop |
| C > 0 and W < C | Enter refund and correction blocks |
| Otherwise, including W = C | No refund or correction inside this comparison |

The EXIT does not return from APPLY_COURT_DECISION or skip all later category registration. It exits the current account loop. There is no simple remaining-budget variable C - W used to cap all the subsequent journal entries; the individual formulas govern the selected amounts.

For example, assuming W = 120 and C = 100, the account loop exits without entering these correction blocks. For W = 100 and C = 100, neither active branch stages a correction. With W = 20 and C = 100, the detailed refund/correction paths below are entered; this does not guarantee that exactly 80 is staged.

Source: Body 6320–6353 and enclosing account loop through 8079.

##### 25. DD: refund post-death payments

Within the strict W < C, C > 0 branch, prepare the following transfers in order. Debit the ordinary loan subaccount and credit L_PYMT_ACC, using the loan's branch and customer on both sides (unlike the separate facility branch/customer used in the ED principal bridge). The transfer records use equal debit and credit amounts and NULL local-currency amount fields. Descriptions identify debt correction and use NVL(DECISION_DESC,COMMENTS).

| Order | Debit subaccount | Gate / transfer amount |
|---:|---|---|
| 1 | PEN_INT_ACC | GNI paid != 0 or NVL(IBS paid,0) != 0; GNI PEN_INT_PAYED + NVL(IBS paid,0) |
| 2 | PEN_MAIN_ACC | Corresponding nonzero paid gate; GNI PEN_MAIN_PEYED + NVL(IBS paid,0) |
| 3 | OVD_INT_ACC | Corresponding nonzero paid gate; GNI OVD_INT_PAID + NVL(IBS paid,0) |
| 4 | INT_TRS_ACC | GNI TRS_INT_PYMT != 0; ABS(NVL(TRS_INT_PYMT,0)) |
| 5 | TRS_CALC_INT_ACC | GNI TRS_CALC_INT_PAYMENT != 0; ABS(NVL(TRS_CALC_INT_PAYMENT,0)) |
| 6 | OVD_CALC_INT_ACC | GNI OVD_CALC_INT_PAYED != 0; ABS(NVL(OVD_CALC_INT_PAYED,0)) |
| 7 | INT_ACC | GNI INT_PAID != 0 or NVL(IBS paid,0) != 0; NVL(GNI INT_PAID,0) + NVL(IBS paid,0) |

The first three sums do not NVL-normalize the GNI field in the amount assignment, although the gate can be true on the IBS side. There is no universal positive-net-amount check or cap by C - W. The ordinary account fields are used even where the GNI aggregates include NPL payments. These are collection entries, not direct balance updates or evidence of posting.

The INT refund block also stages an income-to-INT_ACC pair regardless of whether the contract is WOFF, using matrix MAIN / INT_INCOME and amount K = GREATEST(0,NVL(IBS INT calculation,0) + NVL(IBS OVD_INT calculation,0) - ABS(NVL(NPL_INT_AMOUNT,0) + NVL(NPL_OVD_INT_AMOUNT,0))). It saves K as L_IBS_DEDUCTION after the optional reserve entries. The pair is appended even when K is zero. The later INT balance formula subtracts NVL(L_IBS_DEDUCTION,0).

Source: Body 6354–7446.

##### 26. DD: WOFF reserve and expense accounting accompanying refunds

Inside the applicable refund gates, LOAN_STATUS = WOFF activates additional reserve-related records for PEN_INT, PEN_MAIN, OVD_INT, OVD_CALC_INT and INT. The analogous reserve blocks for INT_TRS and TRS_CALC_INT are commented out and are not executed.

Resolve original reserve and expense account identifiers through GAIA.RESERVE_CALC_PKG.GET_RSV_ACCOUNT_BY_ACC_TYPE with contract number, account type and EXP_FLAG 0/1. For OVD_CALC_INT use the OVD_INT mapping. Resolve both identifiers to ACCOUNT_ID through GL_ACCOUNT_SUB_BALANCE. Lookup exceptions in the latter block write a reserve/expense lookup error to the upload log; the adjacent raise is commented out. The reserve-package calls themselves precede that handler. No explicit fresh-account reset is shown in these blocks.

Let r = L_CCY_RATE, H = the relevant GNI paid amount plus NVL(IBS paid,0), and for the INT path define Q = GREATEST(0,H + ABS(NVL(NPL_INT_AMOUNT,0) + NVL(NPL_OVD_INT_AMOUNT,0)) - (NVL(IBS INT calculation,0) + NVL(IBS OVD_INT calculation,0))). In the INT Q expression the GNI paid field is not NVL-normalized. The additional accounting sequence is:

| Group | Expense → reserve | Reserve → ordinary account | NPL account → currency counter |
|---|---|---|---|
| PEN_INT | H × r on both sides | H × r on both sides | H × r on both sides |
| PEN_MAIN | GREATEST(0,H) × r on both sides | Debit GREATEST(0,H) × r; credit GREATEST(0,H) | GREATEST(0,H) on both sides |
| OVD_INT | H × r on both sides | H × r on both sides | No separate active pair in this refund block |
| OVD_CALC_INT | ABS(GNI paid) × r on both sides | Same amount on both sides | Same amount on both sides |
| INT | Q × r on both sides | Debit Q × r; credit Q | Q on both sides |

Reserve/expense subaccounts use the local-currency convention; the currency counter uses 9000 + loan currency ID. These records use NULL DR_AMOUNT_LC and CR_AMOUNT_LC. Several pairs intentionally differ in transaction amounts between sides as written; the source does not independently validate currency/account compatibility. The PEN_MAIN and INT expressions contain inactive commented-out alternatives; the table reflects the active formulas only.

Source: Body 6384–6525, 6559–6682, 6715–6808, 7139–7258, 7322–7443.

##### 27. DD: ordinary-status correction of post-death penalties and accrued interest

After the refund blocks, LOAN_STATUS != WOFF selects the normal correction path. A NULL status does not satisfy this inequality and falls into the subsequent ELSE, which is ordinarily the WOFF path.

The first two correction groups are PEN_INT and PEN_MAIN. Enter the corresponding gate if the prior write-off is nonzero or the sum of IBS and GNI calculated penalty is nonzero. Stage the matrix income-to-loan penalty account pair with amount NVL(IBS calculation,0) + NVL(GNI calculation,0) - NVL(prior write-off,0). Use matrix OVD_MAIN / PEN_INT_INCOME or PEN_MAIN_INCOME respectively. The signed result is not clamped and the gate does not require the result itself to be nonzero.

For transit accrued interest (TRS_CALC_INT), enter when either the GNI calculated amount or corresponding paid amount is nonzero. Define B = ABS(NVL(current TRS_CALC_INT_AMOUNT,0)), P = NVL(TRS_CALC_INT_PAYMENT,0), C = NVL(TRS_INT_CALC,0). Compute real = B + P, final = GREATEST(0,B - (C + P)), deduction = real - final. Stage matrix OVD_MAIN / INT_INCOME to TRS_CALC_INT_ACC only if deduction > 0.

For overdue accrued interest (OVD_CALC_INT), enter when its GNI calculation or paid amount is nonzero. Read the actual account balance through GLBL_BAKIYE.ACCOUNT_BALANCE using loan branch/customer/account. Set real = NVL(ABS(account balance),0) + NVL(GNI paid,0); final = real - GNI calculated; deduction = real - final. There is no GREATEST on this final balance and the GNI calculated value in the subtraction is not NVL-normalized. Stage matrix OVD_MAIN / INT_INCOME to OVD_CALC_INT_ACC when deduction != 0.

All these correction records use equal transaction amounts, NULL local-currency amounts and loan customer/branch coordinates. They are appended to the existing collection.

Source: Body 7450–7627.

##### 28. DD: overdue interest final-balance decision

The OVD_INT correction gate is true if any of the following is nonzero after the indicated NVL handling: GNI OVD_INT_PAID, prior OVD_INT write-off, GNI OVD_INT_CALC, IBS OVD_INT calculation minus prior OVD_CALC_INT write-off, GNI INT_OVERDUED or IBS INT calculation.

For the following equations, let:
- B = ABS(NVL(current OVD_INT_AMOUNT,0)); M = ABS(NVL(current INT_AMOUNT,0)).
- C = NVL(GNI INT_CALCULATED,0) + NVL(IBS INT calculation,0).
- U = NVL(GNI INT_OVERDUED,0); P = NVL(GNI OVD_INT_PAID,0); I = NVL(IBS OVD_INT paid,0); O = NVL(IBS OVD_INT calculation,0).
- R = B + P.

Evaluate the nested CASE in the exact priority order:

| Order | Condition | Final overdue interest F |
|---:|---|---|
| 1 | B = 0 and GREATEST(0,R-C) > 0 and U > C | GREATEST(0,R-C) |
| 2 | M = 0 and C <= U | GREATEST(0,B-C) |
| 3 | C > M and U > 0 and B = 0 | B (zero) |
| 4 | O > 0 and NVL(L_OVD_CALC_INT_FINAL,0) = 0 | GREATEST(0,B - (NVL(IBS INT calculation,0)+O)) |
| 5 | Otherwise | GREATEST(0,B+I+P-C) |

Set D = R - F. If B = 0 and R > F, save F to L_OVD_INT_ADDITION and replace D with R. The later proposed subtraction of L_OVD_INT_ADDITION from the INT deduction is commented out. When D > 0, append one pair debiting matrix OVD_MAIN / INT_INCOME and crediting OVD_INT_ACC for D + NVL(prior OVD_INT write-off,0). The gate checks D, not this final sum.

Illustration: assume B=100, P=20, I=0, C=30, M=50, O=0 and no earlier special condition applies. F=90, R=120 and D=30. A prior OVD_INT write-off of 5 gives a staged amount of 35. This is an arithmetic example, not a runtime reconciliation.

Source: Body 7630–7723.

##### 29. DD: transit and regular interest final-balance decisions

For INT_TRS, enter if GNI TRS_INT_PYMT != 0 or the current absolute INT_TRS balance is positive. Let B = ABS(NVL(INT_TRS_AMOUNT,0)), P = NVL(TRS_INT_PYMT,0), C = NVL(INT_CALCULATED,0). Compute real = B+P, final = GREATEST(0,B-C), deduction = real-final. Stage matrix OVD_MAIN / INT_INCOME to INT_TRS_ACC for a strictly positive deduction.

Regular INT processing requires prior INT write-off nonzero or combined GNI/IBS INT calculation nonzero, and NVL(L_TRZ_INT_FINAL_BALANCE,0) = 0. It resets its three local real/final/deduction variables and computes:

- T (total remaining interest) = sum of the individual absolute current INT, OVD_INT, OVD_CALC_INT and INT_TRS balances; plus GNI INT, OVD_INT, transit INT, overdue-accrued and transit-accrued payments and IBS INT paid; less GNI INT, overdue-accrued and transit-accrued calculations and IBS INT and overdue INT calculations. Every summand is NVL-normalized.
- R = ABS(NVL(INT_AMOUNT,0)) + NVL(IBS INT paid,0) + NVL(GNI INT_PAID,0) - NVL(L_IBS_DEDUCTION,0).
- C = NVL(GNI INT_CALCULATED,0) + NVL(IBS INT calculation,0); P = NVL(IBS INT paid,0) + NVL(GNI INT_PAID,0); B = ABS(NVL(INT_AMOUNT,0)); S = NVL(GNI TRS_INT_PYMT,0); D_O = NVL(L_OVD_INT_BALANCE_DEDUCTION,0); O = NVL(IBS OVD_INT calculation,0).

The nested final-balance CASE is:

| Order | Condition | Final regular interest F |
|---:|---|---|
| 1 | C > P and B != C-P and S > 0 | If T > 0 use T; otherwise GREATEST(0,B+P+S-C) |
| 2 | Current OVD_INT balance zero, GREATEST(0,L_OVD_INT_REAL_BALANCE-C) > 0 and NVL(INT_OVERDUED,0) > C | GREATEST(0,R-(C-D_O)) |
| 3 | C-D_O < 0 | R |
| 4 | NVL(L_OVD_INT_FINAL_BALANCE,0) = 0 and O > 0 | GREATEST(0,R-(C-D_O)-O) |
| 5 | Otherwise | GREATEST(0,R+NVL(IBS OVD_INT paid,0)-(C-D_O)) |

Set L_INT_DEDUCTION = R-F. Let A = deduction + NVL(prior INT write-off,0). When A > 0 and deduction != 0, stage matrix MAIN / INT_INCOME to INT_ACC for A. When A < 0, reverse the debit/credit direction and stage ABS(A) from INT_ACC to the same income matrix. Equality stages neither; a positive A with zero deduction also stages nothing. Local-currency amounts are NULL.

Several inputs to these CASE expressions depend on earlier conditional blocks; the source does not reset every preceding final-balance or deduction local on each decision. NULL and prior-iteration state therefore require testing rather than assuming each formula starts from a fresh zero state.

Source: Body 7725–7921.

##### 30. DD: WOFF residual account correction

The ELSE of LOAN_STATUS != WOFF prepares additional NPL correction pairs after the refund/reserve handling, using the resolved currency counter as debit, the relevant NPL loan subaccount as credit, equal amounts and NULL local-currency fields.

| Credit group | Gate | Amount |
|---|---|---|
| NPL_PEN_INT | Nonzero absolute current NPL penalty interest and NVL(IBS PEN_INT calculation,0) != 0 | LEAST(absolute current NPL_PEN_INT, NVL(IBS PEN_INT calculation,0)) |
| NPL_PEN_MAIN | Nonzero NPL penalty principal or nonzero combined paid; and NVL(IBS PEN_MAIN calculation,0) != 0 | LEAST(NVL(GNI PEN_MAIN_PEYED,0)+NVL(IBS PEN_MAIN paid,0)+ABS(stored NPL_PEN_MAIN_AMOUNT), NVL(IBS PEN_MAIN calculation,0)) |
| NPL_OVD_INT | Nonzero current absolute NPL overdue interest and COALESCE(IBS OVD_INT calculation, IBS INT calculation,0) != 0 | LEAST(absolute current NPL_OVD_INT, NVL(IBS OVD_INT calculation,0)+NVL(IBS INT calculation,0)) |
| NPL_INT | Nonzero current absolute NPL interest and NVL(IBS INT calculation,0) != 0 | LEAST(absolute current NPL_INT, NVL(IBS INT calculation,0)) |

After NPL_OVD_INT, set the IBS INT calculation local to zero only if the absolute NPL overdue interest balance strictly exceeds the combined IBS overdue and ordinary interest calculations. Equality does not clear it. COALESCE in the gate returns the first non-NULL value, including zero; it is not a sum or an OR of two nonzero checks. No uniform positive clamp is applied to the LEAST results; the NPL_PEN_MAIN expression also uses the raw stored balance inside ABS without NVL.

Source: Body 7923–8079.

##### 31. DD: category registration following the account loop

After the account loop, count LOAN_CATEGORY rows for the document with CATEGORY_CODE = 749 and CATEGORY_END_DATE IS NULL. The count does not restrict subcategory. If zero, insert category 749/1 with the processing FID, DEATH_DATE as begin date, NULL FK_ID and end date, current user and decision number. An open category 749 of any subcategory suppresses the INSERT. This occurs even when the earlier comparison exits the account loop or stages no entries.

Resolve GNI KRD product mappings for IBS codes 96, 87, 83, 71 and 106. If current product is in that mapped list, count open category 667/2 rows. Insert category 667/2 only when count is zero, using package L_DATE as begin date and the same processing FID, current user and decision number. The former end-date update is commented out. Actual product mappings and category names must be obtained from configuration.

No direct journal posting or explicit COMMIT appears in the reviewed DD segment. The product-excluded branch begins at line 8177; common posting, interest stop, history and final control are documented in sections 32–39.

Source: Body 8081–8176.

##### 32. Product exclusion and category-only preparation

The ELSE of the open-loan product predicate URUN_KOD NOT IN (50039,50040) bypasses the earlier detailed ED/DD accounting-entry construction. A NULL product code also fails that predicate and enters the ELSE under PL/SQL conditional semantics. This is an accounting-preparation exclusion, not an unconditional return from the procedure.

| Decision type | Open category existence check | Insert when absent |
|---|---|---|
| ED | Document, category 743, subcategory 2, end date NULL | 743/2, begin date DECISION_DATE |
| DD | Document, category 749 (any subcategory), end date NULL | 749/1, begin date DEATH_DATE |
| Other / NULL | Neither branch selected | No decision-specific category in this block |

The inserted records use L_PTX_FID as OP_TX_FID, NULL FK_ID and end date, GLBL_FWK.GET_USER_NAME and the decision number. The former end-dating UPDATE is commented out. The 667/2 DD mapped-product logic in section 31 belongs to the earlier non-excluded-product branch and is not repeated here.

After either product path, still inside the KDATE IS NULL block, count open category 703 rows for the document without a subcategory predicate. If none exists, insert 703/1 with package L_DATE as begin date, the processing FID, NULL FK_ID/end date, current user and decision number. This common category step is not gated by PR_TYPE, journal count or a separate maturity comparison. A preexisting open category of any subcategory suppresses the insertion.

| Category | Date on insertion | Existing open row that suppresses insertion |
|---|---|---|
| 743/2 | Decision date | 743/2 |
| 749/1 | Death date | Any 749 |
| 667/2 | Package logical date | 667/2 (mapped non-excluded DD products only) |
| 703/1 | Package logical date | Any 703 |

The open-loan gate ends after the upload-log status update. No direct commitment of these category rows is performed here.

Source: Body 8177–8304; see also 5933–5974 and 8081–8176 for the earlier category blocks.

##### 33. Upload status and common transaction registration

For KDATE IS NULL, set SS_KRD22060_0_LOG.OP_STATUS to OK using input batch FID and contract. This update is unconditional within that open-loan block after category processing; it can overwrite earlier nonfatal status messages from component mismatch, counter-account lookup or history checks. For a non-NULL KDATE set the status to the closed-loan message instead.

Neither branch returns or continues to the next cursor record. After the IF ends, call TRN_BROKER.REGISTER with TX_FID and FID both equal to L_PTX_FID, table LOAN_COURT_DECISION, package KRD22060_0_API and NULL procedure. The FID was allocated once before the outer loop and reused by each selected decision, not freshly allocated per contract. The registered table name is the exact literal, distinct from the decision-list table name.

This registration is outside both the KDATE and nonempty-entry gates. The active implementation does not explicitly verify the registered operation state at this point. The earlier commented status update is not the final process-status mutation.

Source: Body 8293–8310.

##### 34. Journal posting and pack classification

Only if L_ACC_TAB.COUNT > 0, assign L_OUT_TX = L_PTX_FID and invoke [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry) with the prepared entries, COURT_DECISION caller ID, IN OUT transaction FID, POST mode and P_IS_EOD = N. This is not an EOD posting request. The local wrapper does not itself implement GL journal creation or accounting validation.

Count GL_JOURNAL_LINES for the returned L_OUT_TX with JE_STATUS = P. If the count is nonzero, update NUMBERPACK to L_PACKNUMBER for all journal lines with that returned FID, not just the posted rows. Earlier detailed ED sets pack 321 and DD sets 322. The excluded-product branch does not assign a pack value, and no universal per-decision pack reset is shown.

The posted-row count is a positive-existence gate, not an assertion that all entries were posted or that each posted row belongs to the current document. If no posted row exists, the procedure does not explicitly raise an error or stop common finalization. The input FID is shared across selected decisions, so previously existing posted rows for that FID may influence this test. Actual behavior of journal creation with a reused FID requires verification of the shared service and transaction data.

Only within the positive-posted-count block initialize L_TRN_AMOUNT to zero and create a fresh L_LOAN_ACCOUNTS_TAB. When entry or posted-count gates are not satisfied, these two locals are not explicitly initialized/reset at this point.

Source: Body 8312–8334.

##### 35. Derive loan-account movements from posted journal rows

Build a grouped movement cursor from posted GL_JOURNAL_LINES and CS_ACCOUNT. The join uses TO_NUMBER(journal CUSTOMER_NO) = account ACCOUNT_NO and journal ACCOUNT_NO = account ACCOUNT_SUB. It does not independently match branch. Require a non-NULL account LOAN_DOC_NO, account type not PYMT and journal TX_FID = L_PTX_FID (the original processing FID, rather than L_OUT_TX used by the preceding existence check).

There is no predicate restricting account LOAN_DOC_NO to the current contract. Group by LOAN_DOC_NO, ACC_TYPE and ACCOUNT_SUB and retain groups whose signed amount sum is nonzero.

Define A for each joined journal row using NVL-normalized entered debit DR and credit CR:

| GL classification from LOAN_API.GET_GL_ACC_ACTIVE_PASSIVE | A |
|---|---|
| A | DR - CR |
| All other values, including NULL | CR - DR |

The row balance B is CS_ACCOUNT.DEBIT - CREDIT + DAILY_DEBIT - DAILY_CREDIT, without explicit NVL on these four fields. The grouped cursor returns:

- amount = -SUM(A)
- balance = MAX(B) - SUM(A)

For account types INT or NPL_INT with returned amount < 0, further assign balance = balance - amount. This does not change the returned signed amount.

For literal MAIN/NPL_MAIN, compare NVL(returned amount,0) with NVL([LOAN_API.get_plan_payment_amount](../loan-api/api-reference.md#get-plan-payment-amount)(current document, returned account type),0), using the delegated default date. When amount is greater than or equal to the scheduled amount set L_HAS_SCHEDULE_UPD_TYPE = Y. No corresponding assignment to N or NULL is made by this comparison, and the flag is not explicitly reset at the start of each selected decision.

Append one LOAN_API.G_LOAN_ACCOUNTS_REC_TYPE for every retained group:

| Record field | Assigned value |
|---|---|
| ACC_TYPE | Grouped account type |
| BRANCH_NO / CUSTOMER_NO | Current contract SUBE_KOD / MUSTERI_NO |
| ACCOUNT_NO | Grouped account subaccount |
| BALANCE | Grouped balance, after the conditional interest adjustment |
| PLAN_AMOUNT | NULL |
| PYMT_AMOUNT | GREATEST(returned amount,0) |
| PYMT_BRANCH_NO / PYMT_CUSTOMER_NO / PYMT_ACCOUNT_NO / TRANCHE_NO | NULL |

The current contract's coordinates are applied even though the grouped query can return another linked document. Negative returned amounts become zero payment amounts, not negative collection payments.

Select DISTINCT MAP_ACC_TYPE from LOAN_ACC_TYPE_MAPPING by exact ACC_TYPE into a scalar variable; no status predicate appears here. Exactly one distinct result is required. If mapping equals MAIN and returned amount is negative, assign L_TRN_AMOUNT = ABS(amount). Multiple qualifying groups overwrite rather than sum that value; the cursor has no ORDER BY.

Illustration: assuming active classification A and a group with credit 40 and no debit, SUM(A) = -40, returned amount = 40, and collection PYMT_AMOUNT = 40. A group with debit 15 and no credit returns -15 and collection payment zero. If its mapping is MAIN, the latter sets L_TRN_AMOUNT to 15. The arithmetic is illustrative, not proof of the correct debit/credit treatment of a real account.

Source: Body 8336–8403.

##### 36. Stop-interest configuration and KRD2204 context

Outside the open-loan, journal-entry and posted-row-count gates, assign L_OPER_TYPE = STOP_INT, KRD2204_0_API.G_CALLER = DIRECT, G_TXFID = L_PTX_FID and G_FID = APEX_KRD2204_0_COLL_P.G_NEW_FID. The procedure reads the collection package's current new FID; it does not visibly create a fresh header in this final block.

Call [LOAN_API.table_log_operation](../loan-api/api-reference.md#table-log-operation) in LOGGING mode for LOAN_STOP_RATIO_INFO, the current document and processing FID. Delete all existing LOAN_STOP_RATIO_INFO rows for the current document. Insert one replacement row:

| Column | Value |
|---|---|
| DOC_NO | Current loan document |
| BEGIN_DATE | LEAST(package L_DATE, contract BITME_TAR) |
| END_DATE | Contract BITME_TAR |
| ACC_GROUP_TYPE | ALL |
| CALC_INT_IN_STOP | N |

This replaces all existing stop intervals for the document rather than appending one interval or preserving their individual settings. If the maturity is earlier than L_DATE, both boundaries equal maturity. A NULL maturity can produce NULL boundaries; no local guard validates them. No direct interest-accrual computation is executed by this INSERT.

The closed-loan message, an unknown decision type, excluded product or absence of posted entries does not by itself skip this block. The active condition is broader than a comment describing maturity-limited processing. The final effects depend on successful snapshot/DML and downstream plan processing.

Source: Body 8405–8427.

##### 37. Tranche allocation, KRD2204 detail log and plan application

When WITH_TRANCHE_INFO_YN = Y, call [LOAN_TRANCHE_API.do_tranche_operation](../loan-tranche-api/api-reference.md#do-tranche-operation) in ALLOCATE mode with operation STOP_INT, processing FID, document, NULL tranche selector, L_TRN_AMOUNT, the loan's SCHEDULE_UPDATE_TYPE, L_HAS_SCHEDULE_UPD_TYPE and the account/tranche collections. The supplied schedule-update type is IN OUT and the has-schedule-update flag is OUT in the shared documented interface; they are not immutable inputs. The actual collection and flag effects are delegated to the tranche service.

After this conditional call, for either loan type, if L_LOAN_ACCOUNTS_TAB is non-NULL and nonempty, iterate FIRST through LAST and INSERT each element into SS_KRD2204_2_LOG. Store the common processing FID and current document plus the element's account type, branch, customer, subaccount, balance, plan amount, payment amount, payment routing coordinates and tranche number. The loop assumes usable contiguous indices; there is no explicit local deletion of existing detail rows for that FID/document before inserting.

Then dispatch by tranche flag:

| Loan configuration | Active calls |
|---|---|
| WITH_TRANCHE_INFO_YN = Y | LOAN_TRANCHE_API.DO_TRANCHE_OPERATION with operation COURT_DECISION, process PAYMENT, same FID/document/collections, NULL tranche selector, L_TRN_AMOUNT, schedule update fields and local L_SCHEDULE_PARAMETRS record |
| All other values | Snapshot LOAN_PAYMENT_PLAN through LOAN_API.TABLE_LOG_OPERATION in LOGGING mode; call KRD2204_0_API.UPDATE_PAYMENT_PLAN with STOP_INT, document, transaction amount 0 and schedule update type only if L_HAS_SCHEDULE_UPD_TYPE = Y, otherwise NULL |

The tranche path intentionally uses different operation labels for its allocation and application calls. The standard path passes literal zero transaction amount rather than L_TRN_AMOUNT. The local L_SCHEDULE_PARAMETRS is declared as a rowtype; no explicit field population is visible in the reviewed procedure. Do not infer its actual defaults or KRD2204's private behavior from this wrapper.

The earlier nonempty-posted gate initializes the account collection only conditionally. Therefore a no-entry/no-posted decision can reach these operations with a NULL or previously populated collection, flag and amount depending on preceding execution. The tranche delegate may alter or initialize its IN OUT collections; no blanket conclusion about a successful no-account call is made. Shared service links identify existing documented interfaces, not a new audit of their source code.

Source: Body 8429–8509.

##### 38. Finalize history, configured plan control and decision status

Call [LOAN_API.finalize_addtional_process](../loan-api/api-reference.md#finalize-addtional-process) with the current document and NULL offer ID. Then invoke [LOAN_API.create_loan_history](../loan-api/api-reference.md#create-loan-history) with operation COURT_DECISION, current document, fresh GLBL.GETSYSDATE, L_PTX_FID and mode I. This history date is obtained at the call, distinct from the package L_DATE used for category and stop configuration.

Select every LOAN_OPERATION_DESC row with OPER_TYPE = COURT_DECISION and PLAN_CONTROL = Y. For each selected row invoke [LOAN_API.do_plan_control](../loan-api/api-reference.md#do-plan-control) with the current document and its default date. No matching configuration row means no plan-control call; multiple matches can trigger repeated calls. Any exemption or tranche delegation in that shared service belongs to its documented implementation.

Finally UPDATE LOAN_COURT_DECISION_LIST by current CONTRACT_NO and input row TX_FID, setting PROCESS_STATUS = Y and PROCESS_TXFID = L_PTX_FID. The UPDATE does not restrict PROCESS_STATUS = N, PR_TYPE, decision number or a unique row ID. It does not set EXECUTE_DATE. Multiple decision rows for the same contract and input batch may be updated together; the pending cursor was already opened before this mutation.

The final status update is not directly gated by a nonempty journal collection, successful positive posted-row count, an open contract or an accepted PR_TYPE. It is reached if the intervening operations complete normally. Accordingly, upload OK and decision PROCESS_STATUS Y are not independent proofs of complete accounting settlement.

Source: Body 8511–8531.

##### 39. Exception, state and transaction boundary

The per-decision WHEN OTHERS captures SQLERRM into L_ERR_TXT and calls RAISE_APPLICATION_ERROR(-20001,SQLERRM). It does not explicitly log a new batch-error row, set decision process status to an error value, perform ROLLBACK, or continue to the next decision. The exception interrupts the normal loop. Assignment to the declared 1000-character error buffer can itself fail for a sufficiently long error. Initialization and pre-cursor batch registration/cleanup are outside that inner exception handler.

There is no explicit active COMMIT or ROLLBACK in APPLY_COURT_DECISION itself. Transaction ownership is therefore external, including behavior of broker, journal, snapshot and schedule services. Earlier handled exceptions can change upload-log values without stopping execution; later statements can overwrite them. Do not promise all-or-nothing behavior or successful posting from the wrapper alone.

The invocation-level FID, mutable local migration cutoff and scalar/collection values not explicitly reset at the start of each decision are important test dimensions. Use controlled target-schema fixtures and authorized accounting review before altering production PL/SQL.

Source: Body 8533–8542; initialization and per-record resets at Body 19–180.

##### 40. Implementation summary and verification scope

| Phase | Source-observed responsibility |
|---|---|
| Intake | Pending batch selection, contract and payment coordinates, initial status messages |
| ED standard | Post-decision payment reduction; ordered current-balance correction |
| ED commercial | Component and second total adjustment, current and historical payment corrections |
| DD | Prior ED credit lookup, post-death calculations/refunds, ordinary and WOFF-specific correction |
| Categories | Decision-specific and common category insertion; explicit product exclusion |
| Accounting | Conditional journal POST, posted-line classification and loan-account collection derivation |
| Plan | Replacement interest-stop interval, tranche or standard plan application |
| Finalization | Additional metadata, history, configured plan control, decision process-status update |

The complete procedure is now organized into source-referenced business-rule sections. This is static documentation of the supplied implementation; it is not a correctness assertion, an accounting approval, or a target Oracle execution result. Independent reconciliation of prior review ranges, exact journal mappings, cross-package contracts, source-line boundaries and fixture-based behavior is part of the synchronization/verification stage.

**Source reference:** current LOAN_CATEGORY_API Body lines 19–8542; shared IBS accessor lines 9536–9617; Specification lines 5–6. Final segment reviewed in this revision: Body 8177–8542.

**Signature**

```sql
procedure apply_court_decision(p_contract_no in varchar2, p_txfid in number);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_contract_no` | IN | Optional contract selector; NULL permits all qualifying non-NULL contracts within the input batch |
| `p_txfid` | IN | Input decision-batch FID; distinct from newly allocated processing FID; NULL does not match pending rows |

**Dependencies:** LOAN_COURT_DECISION_LIST, SS_KRD22060_0_LOG, KRD_TEKLIF_DETAY, LOAN_ACCOUNTS, KRD_TESIS, SP_ACCOUNT_PR, LOAN_OPERATION_HISTORY, LOAN_CATEGORY, CS_ACCOUNT, GL_JOURNAL_LINES, GL_ACCOUNT_SUB_BALANCE, LOAN_ACC_TYPE_MAPPING, LOAN_STOP_RATIO_INFO, SS_KRD2204_2_LOG, LOAN_OPERATION_DESC, IBS.GET_CRD_PERC_ACCOUNTING_SUM, GLBL, GLBL_FWK, GLBL_CCY, GLBL_BAKIYE, GAIA.RESERVE_CALC_PKG, TRN_BROKER, GNI_UTILITY, OAPI_CORE, LOAN_API, LOAN_TRANCHE_API, KRD2204_0_API, APEX_KRD2204_0_COLL_P; [get_pymt_info_from_ibs](#get-pymt-info-from-ibs). See [Dependency register](dependencies.md).

**Errors:** Several validation/lookup handlers update upload-log status without raising; the open-loan OK update can overwrite these messages. Other per-decision failures are re-raised as -20001 with SQLERRM; no explicit local rollback or continuation. Missing posted journal rows are not an explicit error gate for later finalization. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

<a id="inst-accounting-data"></a>
#### inst_accounting_data

**Type:** Procedure

**Description**

Persists one court-decision accounting-detail record containing debit and credit account coordinates, amounts and description, then commits. This is a staging/persistence helper; it does not construct or post a general-ledger journal itself.

##### 1. Input and package context

The public interface accepts a transaction FID, two account/subaccount pairs, one amount, an optional local-currency amount and a description. There is no document-number parameter. The document is obtained from the private package-level G_DOC_NO, declared as VARCHAR2(50) without an initializer at Body line 5.

A full exact-name search of the supplied current Body finds G_DOC_NO only at its declaration and in this INSERT. No assignment or setter is present in the supplied Specification or active Body. Thus the supplied implementation does not establish a populated document context for this procedure; the uninitialized package variable is NULL. The physical INSERT outcome depends on the target schema and triggers. In particular, a later FILL_ACC_TAB lookup requires a usable document value. This is a source observation, not a verified database defect.

##### 2. Persist the accounting record

Insert exactly one row into GAIA.LOAN_COURT_DECISION_ACCOUNTING_INFO using the explicit mapping below.

| Target column | Source |
|---|---|
| FID | NULL |
| DOC_NO | G_DOC_NO |
| DR_ACC | P_DR_ACC |
| DR_SUB | P_DR_SUB |
| CR_ACC | P_CR_ACC |
| CR_SUB | P_CR_SUB |
| AMOUNT | P_AMOUNT |
| AMOUNT_LC | P_AMOUNT_LC |
| TX_FID | P_TX_FID |
| LDESC | P_DESC |

The procedure does not generate FID itself, allocate a transaction identifier, or resolve account/branch/currency information. FID and DOC_NO behavior on insertion must be checked against deployed defaults, constraints and triggers. No conversion, rounding, ABS or NVL is applied to either amount. Omission of P_AMOUNT_LC uses its declared NULL default.

No explicit mandatory-input check, account lookup, positive-amount restriction, duplicate check or existing-row UPDATE appears. Repeated invocations with the same transaction/account values attempt separate INSERTs; database constraints can affect this behavior.

##### 3. Accounting interpretation

A single staged row represents one debit/credit pair with a common transaction amount and a common optional local amount. For example, a supplied amount of 100 and local amount of 170 are stored as those two values without recalculating an exchange rate. If the local amount is omitted, the helper passes NULL into the INSERT rather than deriving 170. These illustrative values do not imply any actual account currency or valid GL mapping.

The record stores neither an independent debit/credit amount for each side nor separate branch values. The [fill_acc_tab](#fill-acc-tab) reader derives both branch values from the linked loan and copies the shared stored amounts to both sides. Any later currency conversion or actual accounting operation belongs to the caller and its posting service.

##### 4. Commit and failure boundary

Immediately after the INSERT, execute COMMIT. No autonomous-transaction pragma is declared in this routine. Therefore the explicit COMMIT can commit other pending changes in the same session transaction, not just this inserted row, and a subsequent caller rollback cannot undo already committed changes. A failing INSERT prevents reaching this explicit commit; there is no local exception handler or ROLLBACK.

The helper does not call LOAN_API.DO_JOURNAL_ENTRY, create loan-operation history or change court-decision processing status. Successful persistence does not establish a successful journal or loan settlement.

##### 5. Integration and source scope

The supplied current Body contains the definitions of INST_ACCOUNTING_DATA and FILL_ACC_TAB but no direct call sites for these names, including within APPLY_COURT_DECISION, based on exact-name search. Their shared staging-table relationship is source-observed; an external caller sequence is not established. Review actual callers, package context and table metadata before relying on this interface.

**Source reference:** current LOAN_CATEGORY_API Body lines 5 and 9763–9794; Specification lines 40–47.

**Signature**

```sql
procedure inst_accounting_data(p_tx_fid in number, p_dr_acc in number, p_dr_sub in number, p_cr_acc in number, p_cr_sub in number, p_amount in number, p_amount_lc in number default null, p_desc in varchar2);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Caller-supplied transaction FID stored in TX_FID; no allocation or validation here |
| `p_dr_acc` | IN | Debit account number copied directly to DR_ACC |
| `p_dr_sub` | IN | Debit subaccount number copied directly to DR_SUB |
| `p_cr_acc` | IN | Credit account number copied directly to CR_ACC |
| `p_cr_sub` | IN | Credit subaccount number copied directly to CR_SUB |
| `p_amount` | IN | Common transaction amount stored unchanged in AMOUNT |
| `p_amount_lc` | IN | Common local-currency amount stored unchanged; omitted argument defaults to NULL |
| `p_desc` | IN | Description stored in LDESC without local transformation |

**Dependencies:** GAIA.LOAN_COURT_DECISION_ACCOUNTING_INFO; private G_DOC_NO package variable; related reader [fill_acc_tab](#fill-acc-tab). See [Dependency register](dependencies.md).

**Errors:** No local business validation or exception handler; DML and commit failures propagate. Document population and target schema behavior are not established. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

<a id="fill-acc-tab"></a>
#### fill_acc_tab

**Type:** Procedure

**Description**

Reads saved court-decision accounting rows for one transaction FID and converts each into a LOAN_API.G_ENTRIES_LIST_REC debit/credit record. It returns a collection through an OUT parameter; it does not perform posting.

##### 1. Initialize and select transaction rows

Create an initialized empty local LOAN_API.G_ENTRIES_LIST_TAB and call DELETE on that local collection before processing. Read GAIA.LOAN_COURT_DECISION_ACCOUNTING_INFO using the sole predicate TX_FID = P_TX_FID.

No document filter, positive-amount restriction, status check, DISTINCT, aggregation or ORDER BY is present. Every matching row is processed independently; the output order is not guaranteed by the query. NULL transaction input does not act as a wildcard.

##### 2. Resolve loan branch for each row

For each staged record, SELECT * INTO a KRD_TEKLIF_DETAY%ROWTYPE using SENED_NO = the staged DOC_NO. Exactly one matching loan is required for every selected record. There is no active-loan, product, customer or account-status condition and no lookup against CS_ACCOUNT to resolve the actual branch of either account.

Both DR_BRANCH_ID and CR_BRANCH_ID are assigned the same loan SUBE_KOD. The source does not derive one branch per staged account. Missing or NULL document, unmatched contract or multiple matching contract records can fail the scalar lookup. No local exception handler converts such errors into skipped entries.

##### 3. Map the staged accounting pair

| Collection field | Assigned source |
|---|---|
| DR_BRANCH_ID / CR_BRANCH_ID | KRD_TEKLIF_DETAY.SUBE_KOD |
| DR_ACCOUNT_NO / DR_ACCOUNT_SUB | Stored DR_ACC / DR_SUB |
| CR_ACCOUNT_NO / CR_ACCOUNT_SUB | Stored CR_ACC / CR_SUB |
| DR_AMOUNT / CR_AMOUNT | Stored AMOUNT |
| DR_AMOUNT_LC / CR_AMOUNT_LC | Stored AMOUNT_LC |
| DR_CUST_TYPE / CR_CUST_TYPE | NULL |
| DR_PERIOD_ID / CR_PERIOD_ID | NULL |
| DR_PRODUCT_ID / CR_PRODUCT_ID | NULL |
| DR_DESC / CR_DESC | Stored LDESC |

The procedure copies the common amount to both sides without conversion, rounding, sign change or a minimum-value rule. A NULL local amount remains NULL in both collection fields. Account currencies, GL segment values and the actual accounting validity are not checked here.

Extend the collection once per row and assign the populated record to its last element. There is no merge or deduplication of rows with identical account coordinates. Repeated records remain separate entries.

For example, assume two staged rows with amounts 100 and 25, each linked to a uniquely matching loan in branch 10. The resulting collection contains two records, each with branch 10 on both sides and equal stored debit/credit amounts of 100 and 25 respectively. It does not return one aggregated record of 125. The example is illustrative rather than a database execution result.

##### 4. Output contract and empty-result behavior

Assign the local collection to P_ACC_TAB only after the loop completes normally. With no matching transaction rows the result is an initialized empty collection, not an application error or an automatically posted zero transaction. With N matching rows and successful loan lookups, the result contains N records. A lookup failure during iteration prevents normal completion of the output assignment; partial records must not be treated as a successful result.

##### 5. Relationship to journal processing

The collection type is shared with [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry), which separately stages journal records, derives local currency amounts when necessary and optionally posts them. FILL_ACC_TAB does not invoke that method. Passing the returned collection to a posting routine is a potential integration pattern, not an observed active call chain in the supplied category package.

The related [inst_accounting_data](#inst-accounting-data) inserts and commits into the same staging table but relies on private G_DOC_NO; its document population must be established before assuming that its rows can be read successfully by this helper. Exact-name search found no direct internal call to FILL_ACC_TAB in the current Body.

##### 6. Transaction and error boundary

No direct DML, explicit COMMIT, ROLLBACK, transaction-FID allocation or local exception handler. Scalar lookup errors, collection errors and other SQL failures propagate. The method does not delete or mark accounting-detail rows as processed; repeated calls can return the same rows. Source rows, physical schema, actual caller behavior and successful journal posting require Oracle verification.

**Source reference:** current Body lines 9796–9835; Specification lines 48–49.

**Signature**

```sql
procedure fill_acc_tab(p_tx_fid in number, p_acc_tab out loan_api.g_entries_list_tab);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_tx_fid` | IN | Exact transaction FID used to select all associated staged rows; NULL is not a wildcard |
| `p_acc_tab` | OUT | OUT initialized LOAN_API.G_ENTRIES_LIST_TAB, one debit/credit record per matching row on successful completion |

**Dependencies:** GAIA.LOAN_COURT_DECISION_ACCOUNTING_INFO, KRD_TEKLIF_DETAY, LOAN_API.G_ENTRIES_LIST_REC, LOAN_API.G_ENTRIES_LIST_TAB; related [inst_accounting_data](#inst-accounting-data) and [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry). See [Dependency register](dependencies.md).

**Errors:** Missing or duplicate loan lookup rows raise NO_DATA_FOUND or TOO_MANY_ROWS; other SQL/collection errors propagate. Empty selection returns an empty collection. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-court-decisions-and-accounting)

---

<a id="domain-charge-off-and-loan-closure"></a>
## Charge-off and loan closure

<a id="do-close-operation"></a>
#### do_close_operation

**Type:** Procedure

**Description**

Prepares a rule-driven automatic loan-closure worklist or executes previously prepared candidates. The public mode selector controls two mutually exclusive branches; it is not a single call that always performs preparation and execution together.

##### 1. Initialize operation context

Resolve the AUTO_CLOSE caller, the passive-account counter through GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_PASSIVE_ACC') and the current logical date through GLBL.GETSYSDATE during declaration initialization. These dependencies are evaluated even for PREP or an invalid mode. The separate package-level L_DATE is used later for contract closure.

Use inclusive branch bounds NVL(P_MIN_ID,1) and NVL(P_MAX_ID,999999), and optional document/rule equality to NVL.

##### 2. Dispatch the processing mode

| UPPER(P_RUN_TYPE) | Active path |
|---|---|
| PREP | Prepare candidates |
| ALL (default) | Prepare candidates only |
| RUN | Process prepared candidates |
| NULL or other | Raise application error -20001 |

The first IF accepts PREP and ALL. The subsequent ELSIF accepts RUN and ALL, but ALL cannot reach it. No independent second execution step follows the preparation branch. To run both paths, the caller must invoke the appropriate separate modes. The message for an invalid mode mentions PREP/RUN, although ALL is accepted by the first branch.

##### 3. PREP: check overdraft account consistency and clear worklist

Select OV contracts with KDATE IS NULL joined to their MAIN accounts having non-NULL ACC_CLOSED_DATE, within the document and branch scope. For each inconsistency invoke R with PREP context and the document.

Delete same-logical-date LOAN_EOD_AUTO_CLOSE rows when their document belongs to a KRD_TEKLIF_DETAY row in the requested document/branch scope. The deletion does not filter CLOSE_PARAM_CODE or CLOSE_DATE. COMMIT immediately, before building replacements.

##### 4. PREP: evaluate configured closure rules

Select LOAN_EOD_AUTO_CLOSE_PARAMETERS rows with VALID = Y and optional PARAM_CODE equality. There is no rule ordering. Construct dynamic PL/SQL with binds for processing date, numeric parameter code and document, embedding the numeric branch bounds and stored PARAM_QUERY into the text.

Insert positional rows into LOAN_EOD_AUTO_CLOSE from KRD_TEKLIF_DETAY. Require KR_STATUS in B/C, branch scope, optional document and membership in the configured PARAM_QUERY. Exclude an already listed document on the same date regardless of rule code. No independent KDATE IS NULL predicate is present in this dynamic selection.

Capture document, branch, customer, main and limit accounts, loan type, currency, contract KDATE and parameter code. Derive the stored limit amount from the scalar CS_ACCOUNT query keyed by customer and LIMIT_HESAP_NO:

`LIM_AMOUNT = NVL(CREDIT,0) + NVL(DAILY_CREDIT,0) - NVL(DEBIT,0) - NVL(DAILY_DEBIT,0)`

Missing scalar account row yields NULL; multiple matching rows can fail the insertion. No branch predicate is present in that scalar query. The configured query determines further business eligibility; no assumption about its actual contents is made.

If two rules qualify the same document, an earlier insertion may suppress a later one because deduplication is document/date based and no ORDER BY defines priority. The inner dynamic exception invokes R with the parameter code. Invoke P(L_SQL) after execution; utility behavior is external. No explicit COMMIT after the insertion loop: the earlier deletion is already committed, but the new worklist is not explicitly committed here.

##### 5. RUN: select existing worklist entries

Read same-date LOAN_EOD_AUTO_CLOSE rows by optional CLOSE_PARAM_CODE, document and branch range. The cursor does not require CLOSE_DATE IS NULL, recheck the current loan status, re-evaluate PARAM_QUERY or recompute the stored limit amount. There is no processed-row marker or explicit ordering in this query.

Allocate a FID per candidate and clear the journal collection. The older KRD2204 staging/validation/execution block is commented out and does not run.

##### 6. RUN: close the limit accounting balance

If ABS(stored LIM_AMOUNT) > 0, construct one journal record with equal debit and credit amounts:

| Side | Branch / account role | Amount |
|---|---|---|
| Debit | Candidate branch, customer and stored limit subaccount | ABS(LIM_AMOUNT) |
| Credit | Candidate branch, configured passive counter, subaccount 9000 + currency ID | ABS(LIM_AMOUNT) |

Both local-currency amount fields and segmentation fields are NULL; description is CLOSE LIMIT. The direction is fixed regardless of the sign of LIM_AMOUNT. When entries exist, delegate POST/EOD to [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry), then record I-mode AUTO_CLOSE loan history with the same FID and captured logical date.

Update KRD_TEKLIF_DETAY.LIMIT_DECREASED_AMOUNT = NVL(existing,0) + stored LIM_AMOUNT for the document. This uses the signed amount, not ABS. For example, a stored limit amount of -50 produces a journal amount of 50 on each side and decreases the metadata value by 50. This is a hypothetical demonstration of the literal formulas, not a validated accounting scenario.

The limit block catches exceptions and invokes R with Lim context. Zero or NULL limit amounts skip the journal/history and metadata update.

##### 7. RUN: account and contract closure

When the worklist's stored CLOSE_DATE is NULL:
- Call LOAN_API.CHANGE_ACCOUNT_STATUS(document,C).
- Update KRD_TEKLIF_DETAY.KDATE to the package-level L_DATE (not the locally refreshed L_SYSDATE).
- For stored loan type OV, invoke LOAN_API.CREATE_OVERDRAFTS with the customer and explicit CLOSE_LOAN mode.

The account-closing call and KDATE update also apply to OV candidates before overdraft reconciliation. This wrapper does not directly update LOAN_STATUS.

Then recheck the OV/MAIN account inconsistency for the selected document and invoke R with RUN context if found. There is no explicit plan control or collateral release in this procedure, and no update marking the worklist candidate closed. Repeated RUN on an unchanged worklist can re-enter the limit and closure paths; actual delegate safeguards require separate verification.

##### 8. Transaction and failure boundaries

The candidate exception invokes R with branch/customer/main-account context and SQLERRM; a COMMIT follows the candidate block on normal continuation. There is no explicit ROLLBACK. PREP commits the scoped deletion independently of subsequent rule evaluation. Prior committed candidates or delegated effects may survive later failures. No runtime validation of configured queries, journal posting or account closure is claimed.

**Source reference:** current LOAN_CATEGORY_API Body lines 9093–9332; Specification lines 12–16.

**Signature**

```sql
procedure do_close_operation(p_param_code in varchar2 default null, p_doc_no in varchar2 default null, p_min_id in number default null, p_max_id in number default null, p_run_type in varchar2 default 'ALL');
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_param_code` | IN | Optional rule filter for preparation and same-date worklist execution; does not scope PREP deletion |
| `p_doc_no` | IN | Optional loan-document selector for preparation, deletion and RUN |
| `p_min_id` | IN | Inclusive lower branch bound; NULL becomes 1 |
| `p_max_id` | IN | Inclusive upper branch bound; NULL becomes 999999 |
| `p_run_type` | IN | Case-normalized PREP/ALL prepares only; RUN executes; explicit NULL or unsupported value raises -20001 |

**Dependencies:** KRD_TEKLIF_DETAY, CS_ACCOUNT, LOAN_EOD_AUTO_CLOSE, LOAN_EOD_AUTO_CLOSE_PARAMETERS, GLBL, GLBL_HESAP, TRN_BROKER, LOAN_API, configured PARAM_QUERY, R and P; [change_account_status](../loan-api/api-reference.md#change-account-status), [create_overdrafts](../loan-api/api-reference.md#create-overdrafts). See [Dependency register](dependencies.md).

**Errors:** Invalid mode raises -20001. Account/contract closure mismatch, configured insertion errors and candidate failures invoke R; no explicit local rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-charge-off-and-loan-closure)

<a id="do-close-loans-ex"></a>
#### do_close_loans_ex

**Type:** Procedure

**Description**

Prepares and executes an alternative automatic loan-closure flow using configured SQL and the same closure worklist. Its dynamic-query contract, counter-account selection, overdraft behavior and worklist finalization differ from DO_CLOSE_OPERATION.

##### 1. Initialize and build worklist

Resolve AUTO_CLOSE caller, configured active-account counter through GLBL_HESAP.GET_ACCOUNT_PR('COUNTER_FOR_ACTIVE_ACC'), and local GLBL.GETSYSDATE. Iterate every VALID = Y rule from LOAN_EOD_AUTO_CLOSE_PARAMETERS, without a rule selector or ORDER BY.

Construct a dynamic block by concatenating INSERT INTO LOAN_EOD_AUTO_CLOSE with the stored PARAM_QUERY. If P_DOC_NO is non-NULL, append an exact document predicate using the supplied value concatenated directly into the SQL text. The code does not quote the document or bind it separately. It assumes a syntactically compatible query exposing alias D and document value suitable for the appended expression. Non-numeric/textual values can require quoting or cause parse errors; do not infer a validated document format.

Execute with two positional IN binds, the local logical date and rule code. The configured fragment here must supply the INSERT's query shape and compatible bind positions. Unlike DO_CLOSE_OPERATION, this wrapper does not build the fixed SELECT list, apply a separate branch/status predicate, explicitly delete existing candidates, deduplicate by document/date, or wrap the dynamic call with its own rule-error handler. Such conditions may be present in configuration but are not established by this Body.

##### 2. Select eligible worklist records

Read LOAN_EOD_AUTO_CLOSE for the captured date, CLOSE_DATE IS NULL and optional exact document equality to NVL. The cursor can include preexisting same-date candidates. It does not repeat rule validity, rule code or branch scope. No ORDER BY or explicit lock appears.

Clear the journal collection per candidate. For nonzero absolute stored LIM_AMOUNT, construct a debit against the customer's stored limit account and a credit against the configured active counter in the candidate branch, with counter subaccount 9000 + CUR_ID. Both amounts are ABS(LIM_AMOUNT); local-currency and segmentation fields are NULL, description CLOSE LIMIT. Allocate the operation FID only when the collection contains entries.

Delegate POST/EOD and create I-mode AUTO_CLOSE history on the local logical date. Update the contract's LIMIT_DECREASED_AMOUNT by adding the signed stored LIM_AMOUNT to NVL(existing,0). Zero/NULL limit skips these operations. The inner handler invokes R with Lim context.

##### 3. Execute account closure by loan type

| Stored loan type | Active closure branch |
|---|---|
| OV | Call LOAN_API.CREATE_OVERDRAFTS with customer only |
| Other, including NULL | Call CHANGE_ACCOUNT_STATUS(document,C), then set contract KDATE = package L_DATE |

The one-argument overdraft call uses the shared public default P_OPER_TYPE = CREATE_OVERDRAFT (as documented in [LOAN_API.create_overdrafts](../loan-api/api-reference.md#create-overdrafts)). This is not the explicit CLOSE_LOAN call used in [do_close_operation](#do-close-operation). The shared default mode includes existing-overdraft reconciliation and a creation path; actual outcomes depend on the shared service. In the OV branch this wrapper does not independently call CHANGE_ACCOUNT_STATUS or update KDATE.

The collateral-release call and KRD_SCOR_TEMINAT_ALAKA_C closure UPDATE are commented out. They are not active eligibility checks or mutations in this procedure.

##### 4. Mark worklist completion

UPDATE LOAN_EOD_AUTO_CLOSE by candidate FID, setting CLOSE_DATE = TRN_DATE from the target row. This is a worklist completion marker, not an independent verification of account or contract closure. No affected-row check or final plan/account consistency control follows it.

Example: a successfully processed same-date candidate with TRN_DATE 10 December receives CLOSE_DATE 10 December and is excluded by a subsequent CLOSE_DATE IS NULL cursor, assuming no newly inserted candidate replaces it. The rule insertion stage itself has no explicit duplicate prevention.

##### 5. Compare the two closure interfaces

| Feature | DO_CLOSE_OPERATION | DO_CLOSE_LOANS_EX |
|---|---|---|
| Execution control | PREP/ALL or RUN | Preparation followed by processing |
| Counter setting | COUNTER_FOR_PASSIVE_ACC | COUNTER_FOR_ACTIVE_ACC |
| Explicit worklist cleanup | PREP, committed | None |
| RUN requires open worklist row | No | Yes |
| OV delegate mode | Explicit CLOSE_LOAN | Default CREATE_OVERDRAFT |
| Worklist close marker | No explicit update | Set by FID |
| OV/MAIN consistency query | PREP and RUN | Not present |

##### 6. Transaction and exception boundary

The per-candidate WHEN OTHERS invokes R with branch/customer/main-account and SQLERRM. COMMIT follows each candidate block on normal continuation. There is no explicit ROLLBACK or independent COMMIT immediately after dynamic preparation; an empty execution cursor does not reach the candidate commit. A prior candidate's commit and external delegated commits are not undone by later failure.

Configuration fragments, counter accounts, delegated behavior and actual accounting/closure results require Oracle verification. The implementation is not treated as a simple alias of DO_CLOSE_OPERATION.

**Source reference:** current Body lines 9334–9458; Specification line 10.

**Signature**

```sql
procedure do_close_loans_ex(p_doc_no in varchar2 default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Optional document selector; concatenated without binding/quoting into preparation SQL and used in execution cursor |

**Dependencies:** LOAN_EOD_AUTO_CLOSE_PARAMETERS, LOAN_EOD_AUTO_CLOSE, KRD_TEKLIF_DETAY, GLBL, GLBL_HESAP, TRN_BROKER, LOAN_API, configured PARAM_QUERY, R; [do_close_operation](#do-close-operation). See [Dependency register](dependencies.md).

**Errors:** Dynamic preparation failures propagate; limit and candidate errors invoke R; no explicit local rollback. See [Error Handling](error-handling.md).

[↑ API Index](#api-index) · [↑ Functional area](#domain-charge-off-and-loan-closure)

---

<a id="domain-payment-collection-and-legacy-ibs"></a>
## Payment collection and legacy IBS

<a id="collect-payment"></a>
#### collect_payment

**Type:** Procedure

**Description**

Collects available funds from eligible customer current accounts into a loan's designated payment account when the overdue balance exceeds the selected payment-account balance. It is a funding-transfer process; this routine does not itself execute the subsequent loan repayment allocation or create loan-operation history.

##### 1. Initialize and reset collection workspace

Resolve COLLECT_PAYMENT caller and capture GLBL.GETSYSDATE. Delete all LOAN_PAYMENT_COLLECTION_INFO rows with NULL OPER_TX_FID and COMMIT. Delete all LOAN_PAYMENT_COLLECT_TEMP_LIST rows and COMMIT separately. These deletions do not honor the supplied document/customer selectors. Their scope and concurrent-session safety depend on the physical table definitions and transaction model.

##### 2. Select active loan candidates

Join KRD_TEKLIF_DETAY, LOAN_ACCOUNTS, KRD_TESIS and CS_ACCOUNT by document and facility customer/payment subaccount. Require:
- Facility document/customer equal to optional P_DOC_NO/P_CUST_NO using NVL equality.
- Customer not equal to the hardcoded bank-customer exclusion.
- KDATE IS NULL.
- Matching SP_URUN_PR product of type KRD without a valid LOAN_CATEGORY_EXCEPTION_LIST product exclusion.
- No KRD_GUARANTEE_RELATIONS link to a KRD_GUARANTEE_MAIN record of subtype C1.
- Nonzero absolute sum of the ten selected normal/NPL overdue and penalty balance buckets.

The ten buckets are OVD_MAIN_AMOUNT, OVD_INT_AMOUNT, OVD_CALC_INT_AMOUNT, PEN_MAIN_AMOUNT, PEN_INT_AMOUNT and their five NPL equivalents, each NVL-normalized. The sum is signed; it excludes ordinary principal/interest, transit balances and legal-expense accounts. The payment-account join does not independently restrict branch, currency or closure status.

Capture the loan currency rate from GLBL_CCY.GET_CUR_RATE, facility payment account/branch, facility start date, and MIN(PLAN_DATE) of standard LOAN_PAYMENT_PLAN rows on/after LOAN_ACCOUNTS.L_DATE with NVL(IS_CLOSED,N) = N. The MAIN account-type filter is commented out; tranche plan tables are not queried by this accessor.

##### 3. Attach collateral value and qualify the deficit

LEFT JOIN non-C1 guarantee records by document. Compute each collateral value as MARKET_PRICE multiplied by the market-currency rate. Aggregate by loan/customer/branch/payment coordinates, currency/rate and dates. Sum the signed overdue buckets, collateral values, and payment-account net balance (credit plus daily credit less debit and daily debit). Multiple collateral matches can repeat the loan/account values before aggregation; there is no preaggregation of the collateral relation by document in the source.

Exclude any document already present in LOAN_PAYMENT_COLLECTION_INFO for the current logical date. Insert candidates where ACC_BALANCE + OVD_AMOUNT < 0. The insertion query orders by start date, next payment date, signed overdue amount, and descending collateral value; the later processing cursor does not specify ORDER BY, so insertion ordering is not a guaranteed processing priority. COMMIT the prepared list.

##### 4. Initialize requested transfer per candidate

Read every row of LOAN_PAYMENT_COLLECT_TEMP_LIST. Clear the journal collection, reset the output FID to NULL, set remaining requested amount R = ABS(OVD_AMOUNT) and preserve that initial value for tracking. The existing payment-account balance is used in candidate qualification but is not subtracted from R. For example, signed overdue -100 and payment balance +30 qualify because their sum is -70, while the requested transfer starts at 100, not 70.

The local converted overdue amount is initialized but not used in the active comparison logic. No immediate repayment posting is performed at this stage.

##### 5. Select customer funding accounts

Select CS_ACCOUNT rows with ACCOUNT_NO equal to the candidate customer, UPPER(ACC_TYPE) = CURRENT, positive net credit balance including daily movements, open account, and a subaccount different from the candidate payment account. Exclude original-account substring values EH and 85 at positions 8–9, and require INSTR(ACCOUNT_FEATURE,'NB') = 0. Ordinary SQL NULL semantics can exclude rows with missing feature/original-account values.

Exclude subaccounts used as the payment account for any active contract of that customer, and subaccounts linked to an open CARDS_ALL record through ACCOUNT_NO or ACCOUNT_SUB_25. The active contract and card exclusions do not require matching branch.

Sort candidates by currency priority:

| Priority | Funding currency |
|---:|---|
| 0 | Same as loan currency |
| 1 | Currency ID 1 |
| 2 | Currency ID 2 |
| 3 | Currency ID 21 |
| 4 | Currency ID 17 |
| 5 | Currency ID 4 |
| 6 | Other |

No secondary ordering is specified within one priority. This ordering does not imply that all selected currencies are usable in the later transfer branch.

##### 6. Check same-day usage and remaining funding amount

For each funding account, count LOAN_PAYMENT_COLLECTION_INFO rows matching its branch/customer/subaccount as PYMT_ACC and the current date. Continue only if this count is zero. Fetch its currency rate and SUM(WITHDRAW_AMNT) from tracking rows on the same date/customer where CURRENT_ACC equals that funding subaccount (no branch restriction in the sum).

Define available funding A = account net amount - NVL(previous logged withdrawals,0). Continue only for A > 0 inside the amount-comparison branches. The earlier count and withdrawal sum use different tracking columns (PYMT_ACC versus CURRENT_ACC).

##### 7. Currency and minimum-amount gate

| Loan currency | Funding currency | Gate |
|---|---|---|
| 1 | 1 | No explicit 0.1 minimum at this gate |
| 1 | Other | R >= 0.1 |
| Other | 1 or same loan currency | R >= 0.1 |
| Other | Different non-1 currency | Not processed |

The gate is distinct from the later two-decimal truncation requirement. No independent validation of nonzero/positive FX rates is present.

##### 8. Determine debit/credit amounts

Let rL be loan currency rate and rF funding currency rate. Compare R × rL with A × rF. Currency ID 1 is treated as the local-currency case in the amount formulas.

| Condition | Debit from funding account | Credit to loan payment account |
|---|---|---|
| R × rL > A × rF | A | A × rF for local loan; A / rL for local funding and foreign loan; A × rF / rL when both foreign; otherwise A |
| R × rL < A × rF | R / rF for local loan and foreign funding; R × rL for foreign loan and local funding; R × rL / rF when both foreign; otherwise R | R |
| R × rL = A × rF | No transfer branch | No transfer branch |

The strict comparisons omit an equality branch. For accepted amounts require TRUNC(debit,2) > 0 and TRUNC(credit,2) > 0. Store journal debit and credit rounded to four decimals, leaving both local-currency amount fields and segmentation fields NULL. Debit the funding account coordinates, credit the candidate customer's facility payment account, and use the collection transfer description on both sides.

Illustration: with local currency, R = 100 and A = 60, the first branch creates a transfer of 60 and leaves remaining request 40. With A = 150, the second branch creates a transfer of 100 and exits the funding loop. With A = 100 and equal rates, neither branch creates an entry. These are source-arithmetic examples, not executed banking tests.

##### 9. Track withdrawals and update remainder

Each accepted journal record is appended to the collection. Before journal posting, INSERT a LOAN_PAYMENT_COLLECTION_INFO row storing processing date, loan/customer/branch, initial overdue request, currencies, payment/funding accounts and next payment date, with OPER_TX_FID NULL. COMMIT each such row.

The recorded withdrawal amount differs by branch:
- When funding is insufficient, log A (funding-currency amount) and reduce R to (R × rL - A × rF) / rL.
- When funding exceeds the request, log R (loan-currency amount), then EXIT the funding-account loop; no explicit R reset follows.

The second logged amount can differ from the actual funding-currency debit when exchange conversion is involved. Subsequent availability calculation subtracts logged withdrawals from funding-account balances without a new unit conversion. These are observed assignments, not confirmed live accounting errors.

For permitted currency/remaining-amount combinations, update the candidate OP_STATUS to OK by customer/document and COMMIT after amount comparison, even if no entry was created due to equality or the truncation gate. A successful full-coverage branch exits before reaching this status update. Consequently OK is not proof of a posted transfer, and a posted transfer does not necessarily imply that this status was set.

##### 10. Post the accumulated journal

If the collection is nonempty, call [LOAN_API.do_journal_entry](../loan-api/api-reference.md#do-journal-entry) with the COLLECT_PAYMENT caller, POST, EOD Y and initially NULL L_OUT_TX. The shared IN OUT FID identifies the posting. The local exception converts a posting failure into -20001 with SQLERRM and customer context.

After the call, UPDATE all current-date tracking rows for the document with NULL OPER_TX_FID to the returned FID. The method does not independently validate the returned identifier, invoke repayment allocation, change the loan payment plan, create loan history or mark the worklist as posted in this final block.

##### 11. Transaction and recovery boundary

Explicit commits occur after both cleanup steps, candidate insertion, each accepted withdrawal log insertion and each reachable OK status update. The final FID-link UPDATE has no explicit COMMIT immediately afterward or at procedure exit. Subsequent commits or caller/delegate behavior determine its persistence.

No outer per-loan rollback/continue handler exists. Posting failure can occur after committed tracking rows have been created; a later invocation deletes NULL-FID rows as part of its global cleanup. This does not establish automatic reversal of journal effects or safe concurrent execution. Validate table isolation, FX units, exact-equality behavior, aggregate cardinality and actual posting on controlled Oracle fixtures before changing production logic.

**Source reference:** current Body lines 8656–9091; Specification lines 18–19.

**Signature**

```sql
procedure collect_payment(p_doc_no in varchar2 default null, p_cust_no in number default null);
```

**Parameters**

| Parameter | Mode | Meaning |
|---|---|---|
| `p_doc_no` | IN | Optional loan-document selector for candidate preparation; global cleanup is not scoped by it |
| `p_cust_no` | IN | Optional facility customer selector for candidate preparation; global cleanup is not scoped by it |

**Dependencies:** LOAN_PAYMENT_COLLECTION_INFO, LOAN_PAYMENT_COLLECT_TEMP_LIST, KRD_TEKLIF_DETAY, LOAN_ACCOUNTS, KRD_TESIS, CS_ACCOUNT, LOAN_PAYMENT_PLAN, SP_URUN_PR, LOAN_CATEGORY_EXCEPTION_LIST, KRD_GUARANTEE_RELATIONS, KRD_GUARANTEE_MAIN, CARDS_ALL, GLBL, GLBL_CCY, LOAN_API, R. See [Dependency register](dependencies.md).

**Errors:** Tracking-sum query errors invoke R with current-account context; posting failures raise -20001 with customer context. Other errors propagate; no outer rollback handler. See [Error Handling](error-handling.md).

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
