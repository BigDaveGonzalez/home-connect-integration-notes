# Home Connect API Rate Limit Management

## Overview

During development and real-world testing, API rate limits became a significant reliability concern.

The following approach was implemented to minimize unnecessary requests and prevent repeated rate-limit violations.

## Local request policy

| Protection | Tested configuration |
|---|---|
| Rolling 24-hour request budget | 200 |
| Request budget per session | 16 |
| Requests per rolling minute | 20 |
| Minimum interval between requests | 1 second |
| Persistent request accounting | Enabled |
| Concurrent integration instances | Prevented |

These are intentionally conservative application-side limits, not official Home Connect API limits.

## Persistent request accounting

Each outgoing cloud request is reserved and recorded before transmission.

The request ledger is stored locally and loaded when the application starts again.

Restarting the application therefore does not reset its request budget.

The rolling time window also prevents a midnight reset from immediately releasing the entire budget.

Requests that fail are included in the local accounting.

## Handling HTTP 429 and 503

When the server returns a rate-limit or service-unavailable response:

1. Suspend the current cloud session.
2. Read the Retry-After response header when available.
3. Persist the required waiting period locally.
4. Prevent new requests during that period.
5. Preserve any existing longer suspension.

When Retry-After is missing or invalid, the tested implementation uses a conservative 24-hour suspension.

This fallback is an application design choice, not a universal Home Connect requirement.

## Prevent concurrent instances

Multiple instances of the same integration can unintentionally multiply API traffic.

The tested implementation uses a local process lock to prevent concurrent instances and a persistent ledger to retain request accounting across restarts.

For distributed installations, a shared coordination mechanism would be required.

## Prefer events over polling

The integration retrieves an initial appliance snapshot and then listens for updates through the official Server-Sent Events (SSE) stream.

Countdowns and dashboard refreshes are calculated locally.

Refreshing the user interface does not trigger a new cloud request.

## Observed results

During a real dishwasher monitoring session on December 28, 2026:

- Approximately 62 minutes of monitoring.
- 13 locally counted calls, including authentication and SSE initialization.
- No additional cloud requests after the SSE stream was established.
- No communication errors during the observed session.
- Successful detection of program completion and subsequent power-off.

## Limitations

These results are based on a real test session, not a long-term endurance benchmark.

The local limits may be too restrictive for integrations requiring more frequent initialization or supporting larger numbers of appliances.

The local request ledger does not measure requests made independently by other applications or installations.

Reliable handling of stream interruptions, reconnections and expired authentication remains essential.

## Reference

[Official Home Connect API documentation — Rate Limiting](https://api-docs.home-connect.com/general/#rate-limiting)
