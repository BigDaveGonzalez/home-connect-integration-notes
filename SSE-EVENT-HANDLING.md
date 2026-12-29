# Home Connect SSE Event Handling

## Architecture

The tested integration combines an initial REST API snapshot with Server-Sent Events (SSE) for subsequent updates.

The interface is updated from locally maintained appliance data, without continuous REST API polling.

## State management

The following information is maintained separately for each appliance:

- Cloud connection status.
- Power state.
- Operating state.
- Active program.
- Program progress.
- Remaining program time.
- Detected completion timestamp.

Connection status, power state and operating state should not be treated as interchangeable values.

A disconnected appliance does not necessarily mean that it is powered off.

## Remaining time calculation

When a valid remaining-time value is received during an active program, the integration records the local receipt time.

The estimated completion time is calculated as:

Estimated completion = receipt time + reported remaining duration.

The displayed countdown is then calculated locally from the estimated completion time.

New valid API updates can revise the estimate.

When data is unavailable, stale, or unsuitable for an active countdown, the interface avoids presenting it as a reliable remaining-time estimate.

## Completion detection

A countdown reaching zero is not sufficient evidence of program completion.

The tested implementation tracks whether an active program has been observed and uses the following Home Connect information to detect completion:

- `BSH.Common.Event.ProgramFinished`
- `BSH.Common.Status.OperationState`
- `BSH.Common.EnumType.OperationState.Finished`

The first detected completion timestamp is retained for the current program.

This timestamp represents the local detection time, not necessarily the exact physical completion time.

The completion memory is reset when a new running program is detected.

## Progress display

Program progress may reach 100% before completion is confirmed.

The tested dashboard limits the displayed progress to 99% while the program is still running and displays 100% when the completed state is confirmed.

This is a presentation safeguard. Original API values are not modified.

## Observed API inconsistencies

During real dishwasher testing, the API briefly reported:

- Remaining time of zero near completion.
- Progress reaching 100%.
- A subsequent remaining-time value of 4,560 seconds.
- Progress returning to zero during the completion transition.

The dashboard continued to display the confirmed completion state rather than interpreting these values as a new cleaning cycle.

This observation is specific to the tested session and should not be generalized to every Home Connect appliance.

## Power-off handling

When valid data confirms that the appliance is powered off, the dashboard displays the powered-off state instead of retaining the completed-program animation.

If communication is unavailable, the last recorded power state must not be presented as a freshly verified value.

## Limitations

This approach was tested on physical Siemens appliances.

Event ordering, missing events and reconnection behavior may vary between device models and firmware versions.

The implementation should not assume that an active SSE connection guarantees that all appliance data is current.

Offline testing and real-world monitoring remain important for identifying unexpected state transitions.

## Reference

[Official Home Connect API documentation — Events](https://api-docs.home-connect.com/events/)
