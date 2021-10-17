# Overriding notification behaviors and formats

There are two kinds of notifications, `HINTS` and `SHOWN`.

`HINTS` are intended to convey a quick and dirty status report and are typically addressed to a `MISSION MANAGER` making a request to the server. In response, a `HINT` message will appear depending on the result indicated by the server. Occasionally, these notifications will also address all such _managers_ with an open dialog.

`SHOWN` are intended to convey a more broadly addressed notification, and are typically addressed to all currently logged in and [`alive`](https://community.bistudio.com/wiki/alive) players. These notifications are typically associated with _mission life cycle_ state transitions, `STARTING`, `COMPLETED` in which ever result, either `SUCCESS` or `FAILURE`, and so on.

Out of the box, the following _reasons_ and string table keys are provided, which we think cover perhaps 80-90% of the most common notification use cases.

|Reason|Key|Description|
|-|-|-|
|`'fob'`|'`STR_KPLIB_MISSIONS_FOB_HINT_FORMAT`'|The manager making the request was not in proximity of an _FOB building_.|
|`'resource'`|'`STR_KPLIB_MISSIONS_RESOURCE_HINT_FORMAT`'|There were insufficient resource, `SUPPY`, `AMMOY`, `FUEL`, or `INTEL`, to pay the mission `COST`.|
|`'debited'`|'`STR_KPLIB_MISSIONS_DEBITED_HINT_FORMAT`'|The mission `COST` was successfuly `DEBITED`; while not a formal state in the life cycle, this condition does show up in the `STATUS`, `KPLIB_preset_missions_status_debited`.|
|`'ready'`|'`STR_KPLIB_MISSIONS_READY_SHOW_FORMAT`'|Indicates that the mission is considered `READY`, to `RUN`, that is.|
|`'success'`|'`STR_KPLIB_MISSIONS_SUCCESS_SHOW_FORMAT`'|Indicates that the players successfully completed complete one or more mission objectives. May be reported depending on the mission `OPTIMISTIC` outlook.|
|`'failure'`|'`STR_KPLIB_MISSIONS_FAILURE_SHOW_FORMAT`'|Indicates that the players failed to complete one or more mission objectives. May be reported depending on the mission `PESSIMISTIC` outlook.|
|`'aborting'`|'`STR_KPLIB_MISSIONS_ABORTING_HINT_FORMAT`'|Reports that the mission is successfully aborting.|
|`'space'`|'`STR_KPLIB_MISSIONS_SPACE_HINT_FORMAT`'|Indicates that there was insufficient `STORAGE SPACE` to receive the _amortized aborting credit_.|
|`'rebated'`|'`STR_KPLIB_MISSIONS_REBATED_HINT_FORMAT`'|The mission `REBATE` was successfully _credited_ to the _FOB zone_ in proximity of the requesting manager.|
