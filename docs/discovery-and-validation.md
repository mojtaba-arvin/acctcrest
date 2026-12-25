# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AcctCrest product concept. It is not an approved execution plan, implementation specification, architecture, or release gate.

## Product questions to resolve

### Users and workflow

- Who is the primary buyer?
- Which roles use the product day to day?
- Which account-management or sales-operations workflow should be addressed first?
- What decision is currently difficult, delayed, or inconsistent for those users?
- What evidence would demonstrate that an explanation or recommendation is useful?

### Product boundary

- Which B2B account types and commercial contexts are in scope?
- What is the distinction between account-level intelligence and existing CRM reporting or revenue-intelligence tools?
- Which workflows belong in AcctCrest, and which should remain in existing systems?
- What evidence supports maintaining a distinct product lifecycle rather than extending an existing system?

### Data, rights, and privacy

- Which CRM and sales-operation information may be used, and who controls it?
- What data rights, customer permissions, and contractual restrictions apply?
- What sensitivity classifications, retention, deletion, and access rules are required?
- How should customer and tenant boundaries be protected?
- What audit evidence is required for access and consequential actions?
- Are any regulated-use constraints relevant to the selected users or workflows?

### Evaluation and evidence

- Which representative account scenarios should be used for evaluation?
- What should count as a correct explanation of a revenue change?
- How should churn and growth signals be evaluated?
- How can incentive analysis be checked against observed commercial outcomes?
- What missing-data, malformed-input, stale-data, and unauthorized-access cases must be tested?
- Which outcomes can be measured reproducibly, and which require user judgment?

### Delivery and naming

- What delivery form is appropriate: application/service, package, SDK, CLI, or another form?
- What compatibility and support expectations would follow from that delivery form?
- Which competitor and adjacent-product comparisons need further research?
- Which package, domain, social-handle, and jurisdiction-specific trademark checks apply to the eventual name?

## Proposed validation expectations

The planning material suggested the following categories as possible acceptance checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, the described workflow should produce the intended account-level output and record relevant assumptions.
2. Outputs should be traceable to their source inputs and to the relevant versions of the data contract and decision logic, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated results.
4. Access boundaries should prevent cross-customer data exposure, and sensitive actions should be auditable.
5. Human review should remain available for consequential decisions where relevant to the selected product workflow and its regulatory or commercial context.

## Evidence required before claims are made

Do not claim product accuracy, churn-prediction performance, revenue uplift, incentive effectiveness, privacy compliance, tenant isolation, or production readiness without evidence appropriate to the claim.

Useful evidence may eventually include representative fixtures, expected outputs, failure cases, repeatable evaluation procedures, security and privacy tests, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, application topology, database, data model, API, event contract, connector strategy, analytical method, scoring system, AI model, deployment platform, or release process.

Those decisions should follow validated user needs, data rights, product scope, and measurable requirements rather than being inferred from this discovery note.
