# LOAN_CATEGORY_API — Business Workflows

[← Back to Overview](README.md)

The eleven diagrams summarize active source-observed routes. Conditional loops, accounting formulas and exception scopes are expanded in the API Reference; the diagrams are not execution traces or verified accounting outcomes.

## Configured category dispatcher

Entry point: [run_loan_category](api-reference.md#run-loan-category).

```mermaid
flowchart TD
  A["Read PROC_NAME not NULL"] --> B["Construct anonymous PL/SQL"]
  B --> C["EXECUTE IMMEDIATE"]
  C --> D{"More cursor rows?"}
  D -->|Yes| B
  D -->|No| E["Return"]
```

No explicit active-flag filter, ordering, commit or per-row exception handler. Configuration controls the called methods.

## Category lifecycle and charge-off

Entry point: [set_charge_off_status](api-reference.md#set-charge-off-status).

```mermaid
flowchart TD
  A["Select valid rule codes other than 1"] --> B["Execute configured candidate SQL"]
  B --> C["Same-date charge-off worklist"]
  C --> D{"Stored rule = 3?"}
  D -->|Yes| E["Target 702/4"]
  D -->|No| F["Target 702/3"]
  E --> G["UPDATE matching category 702 rows"]
  F --> G
  G --> H{"SQL row count zero?"}
  H -->|Yes| I["INSERT open category"]
  H -->|No| J["Continue"]
  I --> J
```

The worklist phase may reuse existing rows and does not repeat the preparation rule-1 exclusion. UPDATE includes ended rows. [set_new_category](api-reference.md#set-new-category) instead ends open rows and inserts a new category; its unused FID is not written. The private close-date helper performs only end-dating.

## Court intake and decision routing

Entry point: [apply_court_decision](api-reference.md#apply-court-decision).

```mermaid
flowchart TD
  A["Allocate one processing FID; clear batch errors"] --> B["Select pending input batch"]
  B --> C["Reset collection and additional data"]
  C --> D["Validate components; load loan, accounts and rate"]
  D --> E{"KDATE is NULL?"}
  E -->|No| F["Closed-loan log message"]
  E -->|Yes| G["Snapshot category"]
  G --> H{"Product NOT IN 50039 / 50040?"}
  H -->|No| I["ED or DD category-only preparation"]
  H -->|Yes| J{"Decision type"}
  J -->|ED| K["Standard or commercial ED correction; 743/2"]
  J -->|DD| L["DD history and corrections; 749/1; mapped 667/2"]
  J -->|Other| M["No decision-specific branch"]
  I --> N["Common 703/1 if absent; upload OK"]
  K --> N
  L --> N
  M --> N
  N --> O["Common transaction and plan processing"]
  F --> O
```

Initial nonfatal validation diagnostics do not terminate execution. Product and KDATE gates do not cover the later common processing. See the 40 sections in the API Reference.

## Standard ED correction

Entry point: [apply_court_decision](api-reference.md#apply-court-decision).

```mermaid
flowchart TD
  A["Read IBS and GNI post-decision payments"] --> B["Adjust total debt; calculate current exposure"]
  B --> C{"Current exposure greater?"}
  C -->|No| D["Update upload diagnostic"]
  C -->|Yes| E["Apply partner/legal exceptions"]
  E --> F["Ordered NPL / penalty / interest corrections"]
  F --> G["Overdue and ordinary principal bridge"]
  D --> H["Register ED category if absent"]
  G --> H
```

Sections 5–11 and 20. Ordinary correction groups use full/partial amounts, whereas partner/legal groups have separate predicates. Principal bridges stage three pairs per selected amount; this is not a direct posting.

## Commercial ED correction

Entry point: [apply_court_decision](api-reference.md#apply-court-decision).

```mermaid
flowchart TD
  A["Second total and component adjustment"] --> B{"Adjusted total below exposure?"}
  B -->|No| H["ED category"]
  B -->|Yes| C{"Principal/legal match and INT/PEN difference?"}
  C -->|Yes| D["A: reserve component differences; INT then PEN"]
  C -->|No| E["B1/B2/B3: full, direct or reserved corrections"]
  E --> F{"Remaining difference positive?"}
  F -->|Yes| G["Historical refunds; residual principal/legal"]
  F -->|No| H
  D --> H
  G --> H
```

Sections 12–20. Strict comparisons omit equality in many current-balance branches; historical refunds use IF/ELSE. Reserved difference is not proof of actual posted adjustment.

## Death decision and reserve accounting

Entry point: [apply_court_decision](api-reference.md#apply-court-decision).

```mermaid
flowchart TD
  A["Find prior processed ED after death date"] --> B["Read posted credits and GNI history"]
  B --> C["Optional pre-migration IBS calculations"]
  C --> D{"Prior write-off vs calculated amount"}
  D -->|Greater| E["Exit account loop"]
  D -->|Equal or no positive calculation| F["No correction branch"]
  D -->|Less and positive| G["Stage post-death payment refunds"]
  G --> H{"WOFF?"}
  H -->|Yes| I["Additional reserve/expense pairs"]
  H -->|No| J["Continue"]
  I --> K["NPL residual corrections"]
  J --> L["Ordinary status balance corrections"]
  E --> M["Category 749/1 and eligible 667/2"]
  F --> M
  K --> M
  L --> M
```

Sections 21–31. WOFF reserve pairs are nested in individual refund gates; a NULL status can enter the later residual ELSE without entering WOFF refund gates. Credit assignments are not grouped sums; migration date is mutable.

## Court posting and finalization

Entry point: [apply_court_decision](api-reference.md#apply-court-decision).

```mermaid
flowchart TD
  A["Register common processing FID"] --> B{"Journal entries exist?"}
  B -->|Yes| C["POST; count posted rows"]
  C --> D{"Posted count nonzero?"}
  D -->|Yes| E["NUMBERPACK; derive account movement collection"]
  D -->|No| F["Snapshot and replace stop intervals"]
  B -->|No| F
  E --> F
  F --> G{"Tranche-enabled?"}
  G -->|Yes| H["STOP_INT / ALLOCATE"]
  G -->|No| I["Detail log when collection nonempty"]
  H --> I
  I --> J{"Tranche-enabled?"}
  J -->|Yes| K["COURT_DECISION / PAYMENT"]
  J -->|No| L["Snapshot standard plan; UPDATE_PAYMENT_PLAN"]
  K --> M["Finalize additional data and loan history"]
  L --> M
  M --> N["Configured plan control"]
  N --> O["Set PROCESS_STATUS Y and processing FID"]
```

Sections 33–39. Finalization is outside the open-loan and posted-count gates. Per-decision exception re-raises -20001; no explicit wrapper commit or rollback.

## Standard automatic closure

Entry point: [do_close_operation](api-reference.md#do-close-operation).

```mermaid
flowchart TD
  A{"Run type"}
  A -->|PREP or ALL| B["Check OV consistency"]
  B --> C["Delete scoped worklist; COMMIT"]
  C --> D["Execute configured preparation SQL"]
  A -->|RUN| E["Read same-date worklist"]
  E --> F["Post nonzero limit; history and metadata"]
  F --> G{"Stored close date NULL?"}
  G -->|Yes| H["Close accounts and contract; OV reconcile"]
  G -->|No| I["OV consistency check"]
  H --> I
  I --> J["Per-candidate COMMIT"]
  A -->|Other| K["Raise -20001"]
```

ALL follows PREP only. RUN does not require an open worklist row and does not write a completion marker.

## Extended closure

Entry point: [do_close_loans_ex](api-reference.md#do-close-loans-ex).

```mermaid
flowchart TD
  A["Execute configured INSERT query fragments"] --> B["Select same-date unclosed candidates"]
  B --> C["Conditional limit posting and history"]
  C --> D{"OV?"}
  D -->|Yes| E["CREATE_OVERDRAFTS default mode"]
  D -->|No| F["Close accounts; set KDATE"]
  E --> G["Set worklist CLOSE_DATE"]
  F --> G
  G --> H["COMMIT candidate"]
```

Uses active counter rather than passive counter. No explicit worklist deletion. The optional preparation document is concatenated, not bound.

## Automatic collection

Entry point: [collect_payment](api-reference.md#collect-payment).

```mermaid
flowchart TD
  A["Global cleanup; separate commits"] --> B["Prepare deficit candidates; COMMIT"]
  B --> C["Find eligible funding accounts by currency priority"]
  C --> D["Subtract tracked withdrawals; currency gate"]
  D --> E{"Converted request vs available amount"}
  E -->|Greater| F["Stage available funds; track; COMMIT"]
  E -->|Less| G["Stage requested amount; track; COMMIT; exit funding loop"]
  E -->|Equal| H["No transfer branch"]
  F --> I["Reachable OK status and COMMIT"]
  H --> I
  I --> J["Continue funding loop"]
  G --> K["POST if collection nonempty"]
  J --> K
  K --> L["Link tracking FID"]
```

Candidate qualification uses payment-account balance, while initial requested amount is absolute overdue total. Equality has no transfer branch. Final FID link has no explicit terminal commit; posting is not loan repayment allocation.

## Independent accounting staging

Entry point: [inst_accounting_data](api-reference.md#inst-accounting-data).

```mermaid
flowchart TD
  A["Input debit/credit and amount"] --> B["INSERT staging row using G_DOC_NO"]
  B --> C["COMMIT session transaction"]
  D["FILL_ACC_TAB by FID"] --> E["Resolve unique contract per row"]
  E --> F["Construct debit/credit collection"]
  F --> G["Return collection without posting"]
```

Shared table relationship only; no direct internal invocation or G_DOC_NO setter found. [fill_acc_tab](api-reference.md#fill-acc-tab) does not post.

## Legacy and portfolio accessors

[is_payed](api-reference.md#is-payed) checks a delegated nonzero sum; [has_payment](api-reference.md#has-payment) checks a positive signed aggregate; [get_pymt_info_from_ibs](api-reference.md#get-pymt-info-from-ibs) returns four mapped amounts. [is_guaarantee](api-reference.md#is-guaarantee) reads QN loan type; [change_ov_status](api-reference.md#change-ov-status) delegates CLOSE_LOAN.

[← Back to Overview](README.md)
