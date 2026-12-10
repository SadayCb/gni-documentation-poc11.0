# LOAN_CATEGORY_API — Overview

[← Loan Management](../README.md)

`GAIA.LOAN_CATEGORY_API` coordinates category-related loan processing, court-decision debt adjustments, charge-off classification, automatic loan closure and payment collection. The package also reads legacy IBS transaction history when evaluating payments and legal decisions.

| Attribute | Value |
|---|---|
| Package | `GAIA.LOAN_CATEGORY_API` |
| Source | Supplied package specification and body |
| Public methods | **14: 11 procedures, 3 functions** |
| Implementation | 9,837 Body lines; one active private helper |
| Documentation status | 14/14 public methods documented; 39 parameters; static structure/source inventory checked; runtime verification pending |

## Documentation

| Page | Scope |
|---|---|
| [Workflows](workflows.md) | Eleven source-observed business workflow diagrams |
| [Data Model](data-model.md) | 38 named source-visible objects and logical associations |
| [Dependencies](dependencies.md) | 14 qualified components and shared package interfaces |
| [API Reference](api-reference.md) | All 14 public methods; 40 court-decision business-rule sections |
| [Error Handling](error-handling.md) | 14-method error register, transaction boundaries and runtime test matrix |

## Functional areas

| Area | Business responsibility | Public methods | API group |
|---|---|---:|---|
| **Category orchestration and classification** | Runs configured category jobs and maintains loan category states | 3 | [View](api-reference.md#domain-category-orchestration-and-classification) |
| **Court decisions and accounting** | Applies court decisions and constructs related accounting entries | 3 | [View](api-reference.md#domain-court-decisions-and-accounting) |
| **Charge-off and loan closure** | Prepares and executes configured loan closure flows | 2 | [View](api-reference.md#domain-charge-off-and-loan-closure) |
| **Payment collection and legacy IBS** | Collects payments and checks historical IBS payment information | 4 | [View](api-reference.md#domain-payment-collection-and-legacy-ibs) |
| **Overdraft and portfolio lookup** | Checks guarantee loan type and requests overdraft closure | 2 | [View](api-reference.md#domain-overdraft-and-portfolio-lookup) |

**Classification note:** these are documentation domains rather than physically separate PL/SQL modules.

## Business architecture

```mermaid
flowchart LR
  A[Configured batch and operations] --> C[GAIA.LOAN_CATEGORY_API]
  C --> K[Loan category and charge-off]
  C --> J[Court decision and accounting]
  C --> P[Payments and IBS history]
  C --> L[Loan and overdraft closure]
  J --> S[LOAN_API shared journal services]
  J --> T[LOAN_TRANCHE_API plan operations]
  P --> I[(IBS / DWMAIN history)]
  K --> D[(Loan and category tables)]
  L --> D
```

The API Reference distinguishes active code from commented alternatives. Static documentation is not proof of Oracle compilation, runtime behavior or accounting correctness. Dynamic configuration, database links and physical table definitions remain external verification items.

For detailed conditions and data updates, refer to the completed [API Reference](api-reference.md).

---

[← Loan Management](../README.md)
