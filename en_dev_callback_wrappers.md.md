# Event handling and callback wrapper philosophy

The philosophy we took approaching event handlers and callbacks was primarily to allow the MISSIONS module state machine be in the driver seat when it comes to directing traffic concerning the momentum when events should occur. This includes the moment when the list of eligible missions is retrieved, as well as the `STANDBY`, `STARTING`, `RUNNING`, and `TEARDOWN` states, `onStateEntered`, `onState`, `onStateLeaving`, and `onTransition`, respectively, in [_CBA state machine_](http://cbateam.github.io/CBA_A3/docs/files/statemachine/fnc_createFromConfig-sqf.html) terms.

We also knew that each of the mission objects need to be able to stand in their own right before the consistency of the state machine callbacks, yet offer quite definitely unique user experience to the mission author, players, etc. So in this way, we allow for authors to connect their own callbacks behind the immediate facade, `'KPLIB_fnc_missions_onStandby'`, `'KPLIB_fnc_missions_onStarting'`, `'KPLIB_fnc_missions_onRunning'`, `'KPLIB_fnc_missions_onTearDown'`, and so forth.

As a framework, we do much of the heavy lifting internally, scaffold, assisting in traffick direction, response, etc, so that mission authors can, for the most part, focus on simply fulfilling the actual mission objectives, without having to concern themselves with the inward facing interface, invocations, responses, etc.

We think maybe it would also be helpful to view how the state machine events align with the framework callbacks. Mapped in terms of the `KPLIB_missionSM` config class.

|cbaSM|moduleSM|module|mission|
|-|-|-|-|
|`KPLIB_missionSM_state_standby::onStateEntered`|`KPLIB_fnc_missionSM_onNoOp`|||
|`KPLIB_missionSM_state_standby::onState`|`KPLIB_fnc_missionSM_onStandby`|`KPLIB_fnc_mission_tryStandby`|`_mission::KPLIB_fnc_mission_onStandby`|
|`KPLIB_missionSM_state_standby::onStateLeaving`|`KPLIB_fnc_missionSM_onNoOp`|||
|`KPLIB_missionSM_state_starting::onStateEntered`|`KPLIB_fnc_missionSM_onStartingEntered`|`KPLIB_fnc_mission_tryPayResources`|`_mission::KPLIB_fnc_mission_onResourcesPaid`|
|`KPLIB_missionSM_state_starting::onState`|`KPLIB_fnc_missionSM_onStarting`|`KPLIB_fnc_mission_tryStarting`|`_mission::KPLIB_fnc_mission_onStarting`|
|`KPLIB_missionSM_state_starting::onStateLeaving`|`KPLIB_fnc_missionSM_onNoOp`|||
|`KPLIB_missionSM_state_running::onStateEntered`|`KPLIB_fnc_missionSM_onNoOp`|||
|`KPLIB_missionSM_state_running::onState`|`KPLIB_fnc_missionSM_onStarting`|`KPLIB_fnc_mission_tryRun`|`_mission::KPLIB_fnc_mission_onRunning`|
|`KPLIB_missionSM_state_running::onStateLeaving`|`KPLIB_fnc_missionSM_onNoOp`|||
|`KPLIB_missionSM_state_tearDown::onStateEntered`|`KPLIB_fnc_missionSM_onTearDownEntered`|`KPLIB_fnc_mission_tryRebate`|`_mission::KPLIB_fnc_mission_onRebated`|
|`KPLIB_missionSM_state_tearDown::onState`|`KPLIB_fnc_missionSM_onTearDown`|`KPLIB_fnc_mission_tryTearDown`|`_mission::KPLIB_fnc_mission_onTearDown`|
|`KPLIB_missionSM_state_tearDown::onStateLeaving`|`KPLIB_fnc_missionSM_onNoOp`|||

Then we can also illustrate the transitions themselves.
|cbaSM|moduleSM|transition|
|-|-|-|
|`KPLIB_missionSM_state_standby`|`KPLIB_fnc_missionSM_onTransit`|`['standby', 'starting']`|
|`KPLIB_missionSM_state_starting`|`KPLIB_fnc_missionSM_onTransit`|`['starting', 'standby']`|
|`KPLIB_missionSM_state_starting`|`KPLIB_fnc_missionSM_onTransit`|`['starting', 'aborting']`|
|`KPLIB_missionSM_state_starting`|`KPLIB_fnc_missionSM_onTransit`|`['starting', 'running']`|
|`KPLIB_missionSM_state_running`|`KPLIB_fnc_missionSM_onTransit`|`['running', 'aborting']`|
|`KPLIB_missionSM_state_running`|`KPLIB_fnc_missionSM_onTransit`|`['running', 'complete']`|
|`KPLIB_missionSM_state_tearDown`|`KPLIB_fnc_missionSM_onTransit`|`['tearDown', 'GC']`|
|`KPLIB_missionSM_state_tearDown`|`KPLIB_fnc_missionSM_onTransit`|`['tearDown', 'standby']`|
|`KPLIB_missionSM_state_tearDown`|`KPLIB_fnc_missionSM_onTransit`|`['tearDown', 'starting']`|
|`KPLIB_missionSM_state_tearDown`|`KPLIB_fnc_missionSM_onTransit`|`['tearDown', 'running']`|
