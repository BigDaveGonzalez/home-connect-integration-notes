# Home Connect Integration Notes

Practical findings from real-world testing of Siemens appliances using the official Home Connect API.

## Purpose

This repository shares integration techniques, experimental results and lessons learned while developing an independent home automation dashboard.

The goal is to help other developers improve reliability, reduce unnecessary API requests and handle appliance state transitions correctly.

## Tested appliances

- Siemens dishwasher
- Siemens washing machine
- Siemens tumble dryer

## Integration approach

- Official Home Connect REST API and OAuth authentication.
- Initial appliance state retrieval.
- Server-Sent Events (SSE) for subsequent state updates.
- Local countdown calculation without continuous API polling.
- Persistent request accounting across application restarts.
- Protection against simultaneous integration instances.
- Persistent backoff when API rate limits are reached.
- Program completion detection based on reported events and operating states, rather than progress alone.
- Explicit handling of unavailable or inconsistent data.

## Real-world test results

### Dishwasher — December 28, 2026

| Metric | Result |
|---|---|
| Monitoring duration | Approximately 62 minutes |
| Total locally counted requests, including authentication | 13 |
| Additional requests after SSE stream establishment | 0 |
| Communication errors during the test | 0 |
| Program completion detected | Yes |
| Subsequent power-off detected | Yes |

These results describe one observed test session. They do not guarantee identical behavior across all appliances or long-running sessions.

## Important observations

A displayed progress value of 100% or a countdown reaching zero does not necessarily provide sufficient confirmation that a program has finished.

During testing, inconsistent program duration and progress values were also observed around completion. Using reported operating states and retaining the detected completion timestamp helped prevent misleading dashboard displays.

## Scope

This is an independent technical documentation project, not a replacement for Home Assistant or an official Siemens or Home Connect integration.

SSE monitoring is already documented by Home Connect. The contribution here is practical testing, defensive implementation techniques and observed appliance behavior.

No private application source code, authentication credentials or personal appliance identifiers are published.

## References and acknowledgements

- [Official Home Connect API documentation](https://api-docs.home-connect.com/)
- [Home Assistant](https://github.com/home-assistant/core)
- [Homebridge Home Connect](https://github.com/thoukydides/homebridge-homeconnect)

Thanks to the open-source community and the developers who share their knowledge and experience.

Further technical notes and anonymized test results will be added as they are reviewed.
