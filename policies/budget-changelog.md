# Policy: Budget Changelog

**Scope**: All National and County government expenditures.

## Requirements
- **MUST** be human-readable and machine-parseable (JSON/YAML).
- **SHOULD** include a `reasoning` field for every expenditure over KSh 1,000,000.
- **MAY** include links to external verification documents (receipts, delivery notes).

## Example
```yaml
commit: "8f3c206d"
author: "Ministry of Health"
date: "2026-02-15"
amount: "50,000,000"
currency: "KES"
project: "Kenyatta National Hospital Upgrade - Phase 1"
items:
  - id: "med-001"
    desc: "Diagnostic MRI Machine"
    cost: "35,000,000"
  - id: "med-002"
    desc: "Staff Training (Radiology)"
    cost: "15,000,000"
tests_passed: true
```

## Failure Modes
- **Orphan Expenditure**: Money spent without a corresponding commit in the changelog.
- **Inflated Diff**: Significant price deviation from the `market-rate.yaml` global config.

## Observability
- Public "Burn-down Charts" for every ministry's budget.
- Real-time alerts for "budget spikes."
