# Mission creation options explained

We will present an example template here and explain the bits that need further explanation. There are a handful of core MISSIONS framework default values that are seeded, regardless of whether they are specified by the contributing author. Authors may override those defaults with mission specific or mission critical values, including notification formats, `'KPLIB_missions_notification_formats'`.

## Default options

The defaults are as follows. Authors do not need to know abotu the preset variables themselves, but to be aware what the variables are that may be overridden.

```sqf
KPLIB_preset_missions_variablesToCreate = [
    ['KPLIB_missions_uuid', '']
    , ['KPLIB_missions_status', KPLIB_preset_missions_status_standby]
    , ['KPLIB_missions_args', []]
    , ['KPLIB_missions_name', '']
    , ['KPLIB_missions_title', '']
    , ['KPLIB_missions_cost', []]
    , ['KPLIB_missions_briefing', []]
    , ['KPLIB_missions_imagePath', '']
    , ['KPLIB_missions_thumbnailPath', '']
    , ['KPLIB_missions_requests', []]
    , ['KPLIB_missions_notification_formats', createHashMapFromArray [
            ['fob', "STR_KPLIB_MISSIONS_FOB_HINT_FORMAT']
            , ['resource', 'STR_KPLIB_MISSIONS_RESOURCE_HINT_FORMAT']
            , ['debited', 'STR_KPLIB_MISSIONS_DEBITED_HINT_FORMAT']
            , ['ready', 'STR_KPLIB_MISSIONS_READY_SHOW_FORMAT']
            , ['success', 'STR_KPLIB_MISSIONS_SUCCESS_SHOW_FORMAT']
            , ['failure', 'STR_KPLIB_MISSIONS_FAILURE_SHOW_FORMAT']
            , ['aborting', 'STR_KPLIB_MISSIONS_ABORTING_HINT_FORMAT']
            , ['space', 'STR_KPLIB_MISSIONS_SPACE_HINT_FORMAT']
            , ['rebated', 'STR_KPLIB_MISSIONS_REBATED_HINT_FORMAT']
        ]
    ]
    , ['KPLIB_fnc_missions_getVariablesToClone', { KPLIB_preset_missions_variablesToClone; }]
    , ['KPLIB_fnc_missions_getVariablesToPreserve', { KPLIB_preset_missions_variablesToPreserve; }]
    , ['KPLIB_fnc_missions_getVariablesForMgr', { _this call KPLIB_fnc_missions_getVariablesForMgr; }]
    , ['KPLIB_fnc_missions_getTelemetryForMgr', { _this call KPLIB_fnc_missions_getTelemetryForMgr; }]
    , ['KPLIB_fnc_missions_onRefreshProximity', {}]
    , ['KPLIB_fnc_missions_onRefreshTimers', {}]
    , ['KPLIB_fnc_missions_onRefreshFunctionalVariables', {}]
    , ['KPLIB_fnc_missions_onRefreshMarkers', {}]
    , ['KPLIB_fnc_missions_onStandby', {true}]
    , ['KPLIB_fnc_missions_onStarting', {true}]
    , ['KPLIB_fnc_missions_onRunning', {true}]
    , ['KPLIB_fnc_missions_onTearDown', {true}]
];
```

## Variables explained

Some variables may refer to entries in the `stringtable.xml` file, using `FIRE DRILL` as an example.

|Key|Description|
|-|-|
|`'KPLIB_missions_name'`|`'STR_KPLIB_FIREDRILL_MISSIONS_NAME'`|
|`'KPLIB_missions_title'`|`'STR_KPLIB_FIREDRILL_MISSIONS_TITLE'`|
|`'KPLIB_missions_briefing'`| Refers to the triplet supporting `OVERVIEW`, `SUCCESS`, and `FAILURE` messages in the mission briefing, `['STR_KPLIB_FIREDRILL_MISSIONS_BRIEFING_OVERVIEW_TEXT', 'STR_KPLIB_FIREDRILL_MISSIONS_BRIEFING_SUCCESS_TEXT', 'STR_KPLIB_FIREDRILL_MISSIONS_BRIEFING_FAILURE_TEXT']`|
|`'KPLIB_missions_cost'`|The mission `COST`, in the form, `[_supplyCost, _ammoCost, _fuelCost, _intelCost]`; may also be empty, `[]`. Must be assessed in proximity to an _FOB building_, therefore, must be initiated by a `MISSION MANAGER` `'start'` request.|
|`'KPLIB_missions_imagePath'`|Usually referring to a resources path, i.e. `'res\missions\pathto\mission.paa'`.|
|`'KPLIB_missions_thumbnailPath'`|Ditto, i.e. `'res\missions\pathto\thumbnail.paa'`.|

## Functions explained

The first couple of functional overrides allow the mission to be enabled in a mission specific manner, as well as to provide _variables|telemetry_ for use with the `MISSION MANAGER` dialog.

|Key|Description|
|-|-|
|`'KPLIB_fnc_missions_enabled'`|Provides a mission specific functional interface, i.e. to a CBA checkbox setting.|
|`'KPLIB_fnc_missions_getVariablesForMgr'`|Provides a mission specific functional interface returning the _variables for use with manager briefing_; defaults to `KPLIB_preset_missions_variablesForMgr`. In the form, `[[_variable, _default], ...]`, and bypasses any that are `nil` in the process.|
|`'KPLIB_fnc_missions_getTelemetryForMgr'`|Provides a mission specific functional interface returning the _telemetry for use with manager briefing_; defaults to `KPLIB_preset_missions_telemetryForMgr`. In the form, `[[_variable, _flags], ...]` and aligns to both whether `_variable` is not `nil` as well as whether the `'KPLIB_missions_status'` flags are set.|

There are also several overrides which are invoked at regular intervals between state machine clockwork state, transition, and related evaluations.

|Key|Description|
|-|-|
|`'KPLIB_fnc_missions_onRefreshProximity'`|Refreshes aspects related to the mission having to do with units, assets, or other simulated objects in proximity of the mission itself.|
|`'KPLIB_fnc_missions_onRefreshTimers'`|Refreshes any timer elements influenced by various aspects, units, assets, or other conditions, pertaining to the mission itself.|
|`'KPLIB_fnc_missions_onRefreshFunctionalVariables'`|Refreshes miscellaneous variables, especially those whose point of origin may be more mission specific or functional in nature.|
|`'KPLIB_fnc_missions_onRefreshMarkers'`|Refreshes the marker or markers associated with the mission.|

Last but not least we have the functions in at least direct indirect support of state machine operations.

|Key|Description|
|-|-|
|`'KPLIB_fnc_missions_onStandby'`|Callback responding during the `STANDBY` state. If applicable, authors should signal `KPLIB_preset_missions_status_start` when conditions are met.|
|`'KPLIB_fnc_missions_onStarting'`|Callback responding during the `STARTING` state. When applicable, authors should signal `KPLIB_preset_missions_status_ready` when conditions are met.|
|`'KPLIB_fnc_missions_onRunning'`|Callback responding during the `RUNNING` state. When conditions are met, authors should signal `KPLIB_preset_missions_status_success` or `KPLIB_preset_missions_status_failure` or both as appropriate.|
|`'KPLIB_fnc_missions_onTearDown'`|Callback responding during the `TEARDOWN` state. When conditions are met, authors should signal either `KPLIB_preset_missions_status_standby`, or clear `STATUS` to `KPLIB_preset_missions_status_zero` in order for _garbage collection_ (GC) to occur. |

## Notification options explained

The `'KPLIB_missions_notification_formats'` [`HASHMAP`](https://community.bistudio.com/wiki/Category:Command_Group:_HashMap) is somewhat unique in that most of the formats are canned and are probably sufficient for most requirements. However, authors may override any number of them in a mission specific manner. The framework will merge in those changes, overriding the defaults, as appropriate to do so.

Using the `CIVILIAN INFORMANT` mission as an example, we override the following notification formats.

```sqf
// ...
[
    ...
    , ['KPLIB_missions_notification_formats', createHashMapFromArray [
        ['ready', 'STR_KPLIB_CIVINFO_MISSIONS_READY_SHOW_FORMAT']
        , ['success', '']
    ]
];
```

In this case, there is a mission specific `'STR_KPLIB_CIVINFO_MISSIONS_READY_SHOW_FORMAT'` format for our use. Additionally, we clear the requirement for a 'success' notification, given the fact that we defer that aspect to the `CAPTIVES` module to do the notification for us.

We will elaborate on more of the functional aspects of the _notifications_ approach in a later section.