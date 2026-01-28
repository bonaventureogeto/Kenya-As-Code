# Policy: Procurement as PRs

**Scope**: All government tenders and supply chain activities.

## Requirements
- **MUST** be open for "Code Review" (Public scrutiny) for at least 14 days.
- **SHOULD** receive at least 3 competitive "bids" (PR branches).
- **MUST** document any "Conflict of Interest" (Importing related-party libraries).

## Example Flow
1. Ministry opens an `issue`: "Need 500 laptops for school X."
2. Vendors fork the repo and submit `PRs` with their quotes and specs.
3. Automated "Linter" checks if the vendor is a registered business and tax-compliant.
4. "Reviewers" (Citizens) comment on quality/price.
5. Best PR is merged; contract is automatically generated.

## Failure Modes
- **Ghost Prs**: Fake companies submitting bids.
- **Shadow Merging**: Awarding contracts without a public PR.

## Observability
- `Procurement Graph`: Visualizing the relationship between vendors and government officials.
