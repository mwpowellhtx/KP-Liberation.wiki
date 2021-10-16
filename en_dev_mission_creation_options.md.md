# Mission creation options explained

We will present an example template here and explain the bits that need further explanation. There are a handful of core MISSIONS framework default values that are seeded, regardless of whether they are specified by the contributing author. Authors may override those defaults with mission specific or mission critical values, including notification formats, `'KPLIB_missions_formats'`.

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
    , ['KPLIB_missions_formats', createHashMapFromArray [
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
    , ['KPLIB_fnc_missions_onStandby', {true}]
    , ['KPLIB_fnc_missions_onStarting', {true}]
    , ['KPLIB_fnc_missions_onRunning', {true}]
    , ['KPLIB_fnc_missions_onTearDown', {true}]
];
```