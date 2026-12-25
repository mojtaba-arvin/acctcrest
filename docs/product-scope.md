# Product scope

## Product boundary

AcctCrest is a B2B account-level commercial intelligence and decision-support concept. It combines CRM and sales-operation context to help users understand account performance and consider evidence-based commercial actions.

The intended boundary is an intelligence layer over existing CRM and operational information. AcctCrest is not defined as a replacement CRM or a new system of record.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Account context | Bring CRM and sales-operation context together at the B2B account level. | Part of the stated product concept; detailed requirements remain open. |
| Revenue-change explanation | Help users understand changes in account revenue. | Part of the stated product concept; explanatory method is undecided. |
| Churn and growth signals | Surface potential account-retention risks and growth opportunities. | Part of the stated product concept; signals and evaluation criteria are undecided. |
| Incentive evaluation | Help assess commercial incentives in the context of account performance. | Part of the stated product concept; methodology and policy are undecided. |
| Next-action recommendations | Suggest evidence-based actions for user consideration. | Part of the stated product concept; action taxonomy and approval boundaries are undecided. |
| Evidence traceability | Make the information and assumptions behind outputs reviewable. | Proposed validation expectation; not an implemented capability claim. |

## Commercial context

The product idea is broader than conversation or deal analysis alone. The research identifies sales-operation context such as visits, orders, and incentives as relevant to account-level commercial interpretation.

This does not finalize which records are required, which source systems will be connected, or whether every listed category will be in the first product scope.

## Non-goals and boundaries

The following boundaries should be preserved when describing the product:

- **Not a CRM replacement.** The product is positioned over existing CRM and sales-operation information.
- **Not conversation analytics alone.** Its intended account intelligence includes operational commercial context beyond calls and deal conversations.
- **Not an autonomous commercial authority.** The documented outcome is decision support and recommendations; the documents do not establish automatic execution of commercial actions.
- **Not a proven deployed product.** This repository documentation does not establish implementation, customer adoption, production operation, or measured outcomes.

## Scope still to be resolved

The following topics remain open and must not be presented as settled requirements:

- primary user, buyer, and supported organizations;
- account lifecycle and supported commercial workflows;
- exact CRM and operational data categories;
- data ownership, rights, policy, and tenant boundaries;
- definitions of churn, growth opportunity, revenue change, and incentive effectiveness;
- recommendation review and approval boundaries;
- measurable product outcomes and acceptance criteria; and
- release, distribution, and support expectations.

## Relationship to implementation

This document defines only the product-level boundary currently supported by the concept. It intentionally does not prescribe services, components, databases, models, APIs, integration patterns, or deployment topology.
