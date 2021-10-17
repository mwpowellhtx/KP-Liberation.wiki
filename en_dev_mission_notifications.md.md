# Overriding notification behaviors and formats

There are two kinds of notifications, `HINTS` and `SHOWN`.

`HINTS` are intended to convey a quick and dirty status report and are typically addressed to a `MISSION MANAGER` making a request to the server. In response, a `HINT` message will appear depending on the result indicated by the server. Occasionally, these notifications will also address all such _managers_ with an open dialog.

`SHOWN` are intended to convey a more broadly addressed notification, and are typically addressed to all currently logged in and [`alive`](https://community.bistudio.com/wiki/alive) players. These notifications are typically associated with _mission life cycle_ state transitions, `STARTING`, `COMPLETED` in which ever result, either `SUCCESS` or `FAILURE`, and so on.

## Notification hash map

Out of the box, the following _reasons_ and string table keys are provided, which we think cover perhaps 80-90% of the most common notification use cases. These are expressed by the [`HASHMAP`](https://community.bistudio.com/wiki/HashMap) by the `'KPLIB_missions_notification_formats'` variable. If your mission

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

## Notifications by convention

Notification formats receive both `TITLE` and `REASON` in their [`format`](https://community.bistudio.com/wiki/format) strings, i.e. literally:

```sqf
// Of course this would not be a well written message, it is for academic illustration use only
private _message = format ["This is the title %1 and the reason %2", _title, _reason];
```

Formats associated with `debit` or `credit` reasons also include the associated `SUPPLY`, `AMMO`, `FUEL`, and `INTEL`. In the case of the _credit_, for `REBATE` purposes, that may be the _amortized cost_ being rebated.

```sqf
private _message = format ["This is the title %1 and the reason %2, supply %3, ammo %4, fuel %5, intel %6", _title, _reason, _supply, _ammo, _fuel, _intel];
```

## Overriding the default notification behavior

Mission authors may override certain `REASON` codes related to their missions. This is done by specifying the `'KPLIB_fnc_mission_onNotify'` functional variable on _mission creation_. The function will receive the same `[_mission, _reason]` arguments, which your function may respond to in kind. The only caveat is that the function should return `BOOL`, `true` when notification has been handlede, `false` when the default behavior is acceptable.

One example of this is the `CIVILIAN INFORMANT` mission whereby we respond to the `'ready'` _reason_ with a customized notification aligned with that mission. In that case, we wanted to report the `UNIT` [`name`](https://community.bistudio.com/wiki/name) as well as the `SECTOR` original marker text (i.e. `KPLIB_fnc_sectors_getOriginalMarkerText`).

## Shown notification side alignment

There are several notifications available in the refactored framework, each of which are aligned by `SIDE`, i.e. `KPLIB_notification_west`, `KPLIB_notification_east`, `KPLIB_notification_civ`, and `KPLIB_notification_guer`. Mission authors relay this as an option during mission creation, using the `'KPLIB_missions_side'` variable.
