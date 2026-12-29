# Real-World Home Connect Tests

## Test environment

- Physical Siemens appliances.
- Official Home Connect cloud API.
- Independent Windows-based monitoring application.
- Initial REST API snapshot followed by SSE monitoring.
- Local dashboard updates and persistent request accounting.

## Test 01 — Dishwasher

Date: December 28, 2026

Program: Swiss Express 1h (Quick65).

### Request accounting

| Operation | Count |
|---|---:|
| Authentication-related calls | 2 |
| Initial snapshot requests | 10 |
| SSE stream initialization | 1 |
| Additional requests after SSE initialization | 0 |
| Total locally counted calls | 13 |
| Communication errors | 0 |

### Observed sequence

| Time (local) | Observation |
|---|---|
| 16:51:17 | SSE stream established |
| 16:51:26 | Running state observed |
| 17:53:32 | Completion detected and timestamp recorded |
| 17:54:32 | Power-off detected |

A transient return to 4,560 seconds of remaining program time and 0% progress was recorded around program completion.

The dashboard retained the confirmed completed state instead of displaying a new running cycle.

### Result

Successful monitoring of the complete observed cycle, including completion and subsequent power-off.

## Test 02 — Washing machine

Date: December 29, 2026

Program: Cotton.

### Observations

- Initial program progress was unavailable.
- Progress subsequently became available.
- Estimated completion time was updated during operation.
- Program completion was detected at 17:02:59 local time.
- The dashboard displayed the completed state and 100% progress.
- The powered-off state was displayed after the appliance was switched off.

### Result

Successful end-to-end visual validation of the washing machine monitoring behavior.

## Tumble dryer

The tumble dryer is also integrated into the monitoring application.

A separate detailed test record is not included in this initial publication.

## Conclusions

An event-driven monitoring approach can substantially reduce unnecessary cloud requests.

The observed dishwasher test required only 13 locally counted calls for approximately 62 minutes of monitoring.

Correct interpretation of operating state, progress, power state and completion events is important for avoiding misleading dashboard information.

## Validation limits

- These are individual real-world test observations.
- They are not controlled comparisons against other Home Connect integrations.
- They do not prove long-term connection reliability.
- Results may vary with appliance model, firmware and cloud behavior.

Only anonymized observations and numerical results are included. Raw credentials
