# Policy: Web Performance SLA

**Scope**: All citizen-facing digital services (Citizen, eCitizen, KRA, etc.).

## Requirements
- **MUST** have an uptime of 99.9% (3 nines).
- **SHOULD** have a TTFB (Time To First Byte) of under 200ms.
- **MUST NOT** require "manual office visits" for services that are digitized.

## Performance Metrics
| Metric | Threshold | Penalty |
|--------|-----------|---------|
| Uptime | < 99% | Automatic 10% salary cut for IT Director |
| Load Time | > 2s | Public apology + 1-week free service for users |
| API Success Rate | < 95% | Mandated code audit by Mctaba Labs |

## Failure Modes
- **Digital Bureaucracy**: Online forms that still require you to "print and bring to Nairobi."
- **Broken Auth**: OTPs that take 2 hours to arrive.

## Observability
- Public Status Page (status.kenya.go.ke).
- Latency heatmap by county.
