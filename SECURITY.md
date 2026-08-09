# Security policy

Report vulnerabilities privately to `contact@ali-hasanov.com`. Do not disclose credentials, customer information, authentication bypasses, or exploitable model endpoints in a public issue.

## Data and model security

- Never commit production customer, order, payment, or voice data.
- Keep database, JWT, Redis, and provider credentials in environment variables.
- Treat model artefacts and serialized Python objects as executable, trusted-build inputs.
- Validate upload type, size, and ownership before processing.
- Require authorization on analytics, recommendation, order, and administrative endpoints.
- Log identifiers and decisions without logging raw sensitive payloads.

## Responsible use

Recommendations and forecasts are decision-support outputs. Monitor cold-start behavior, category coverage, feedback loops, and performance drift. High-impact operational actions require an accountable human owner and a documented fallback.

Only the latest revision is supported.
