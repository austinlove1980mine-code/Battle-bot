# Security Review: API Schema Shift Monitor Prototype

**Scope:** Review of the FastAPI prototype provided in the conversation. The prototype source itself is not included in this repository; line references below refer to the supplied snippet.

## Findings

| # | Severity | Lines in supplied snippet | Finding | Confidence |
|---|----------|---------------------------|---------|------------|
| 1 | 🟡 MEDIUM | 74-77 | The webhook endpoint is unauthenticated. A caller who reaches it can register the first payload as the endpoint's trusted baseline, undermining monitoring integrity. | 9/10 |
| 2 | 🟡 MEDIUM | 22-24, 86-89 | Untrusted endpoint and payload-derived text is inserted into Slack mrkdwn without escaping, which can forge or distort alert content. | 8/10 |
| 3 | ⚪ LOW | 37-63, 74-81 | Valid non-object JSON payloads can cause a server error because comparison assumes dictionaries. | 9/10 |
| 4 | ⚪ LOW | 37-63 | Arrays are checked only by their outer type; schema changes inside array elements go undetected. | 9/10 |
| 5 | ⚪ LOW | 12, 74-81 | Baselines exist only in process memory, so they are lost on restart and can differ across worker processes. | 9/10 |

## Recommended mitigations

- Authenticate webhook senders and authorize baseline registration; do not trust arbitrary first requests as baselines.
- Escape untrusted values for Slack formatting, or use a safe plain-text representation that cannot break out of code formatting.
- Validate the top-level JSON type and return a clear client error for unsupported shapes.
- Compare array item schemas, including nested objects and type variation.
- Persist baselines in shared durable storage and define controlled baseline update/versioning behavior.

## Review note

This is a prototype review, not a penetration test. The findings are based on the code supplied in the conversation and were not verified against a deployed service.