# Authoring secondary mission primer

We will review the specifics in another section, but for now, we want to focus on the high points.

## Sidebar

We like providing your _secondary mission functions_ in terms of the `class CfgFunctions {}`, but this is beyond the scope of this page, strictly speaking <sup>[1]</sup>. We generally suggest the following protocols, however.

```hpp
class yourmission {
    file = "modules\nnnn_yourmission\fnc";

    class yourmission_presets {};

    class yourmission_settings {};

    // Is your opportunity to connect the dots with presets, CBA settings, etc
    class yourmission_onPreInit {
        preInit = 1;
    };

    // We recommend creating and registering missions during this initialization phase event handler
    class yourmission_onPostInit {
        postInit = 1;
    };
};
```

Where `file` is the path to your code behind, and your function file names are aligned by `fn_yourmission_presets.sqf` names, which yields `KPLIB_fnc_yourmission_presets` variables in the [`missionNamespace`](https://community.bistudio.com/wiki/missionNamespace), for instance.

Also specifying any other configuration functions that are useful in supporting your mission, stateful callbacks, etc. Also, we do not provide comments apart from instructional ones here, but best practice suggests you should comment the configuration functions with a brief one liner.

The refactor framework includes several templates for these event handlers, functions, etc, as well as boilerplate comments. We strongly recommend following that blueprint when you decide to throw in as a mission author.

You may also include the `MISSIONS` module `defines.hpp` for some helpful convenience macros, i.e.

```sqf
#include "..\..\0904_missions\defines.hpp"
```

|<em><b>NOTE</b></em>|
|-|
|<em>We reserve the right to renumber modules at a moments notice in order to better align modules, make room for new modules, and so on. We will make every effort to change all instances of a path when that occurs, but sometimes these things slip through the cracks and show up as a regression.</em>|

## Artwork

We recommend providing at least two PAA images. Start from your PNG format or proprietary source to begin with. We like to run with [_paint.net_](https://getpaint.net/download.html), but you are free to run with whatever you are comfortable with, perhaps [_Gimp_](https://gimp.org/downloads), for instance, is another popular one.

The briefing image should be dimensions 1024x512 for best results; yes, that is 1024 wide by 512 tall. We find that scales the best in the dialog real estate without sacrificing too much in the way of detail. This is the image that will display while the mission remains in `STANDBY`, as well as for missions that do not require usage of the map control.

Authors should also provide a thumbnail icon, perhaps a 32x32 or even 16x16, for use with the missions [`LISTNBOX`](https://community.bistudio.com/wiki/CT_LISTNBOX) control.

## Creating a mission

Create a mission using the `KPLIB_fnc_missions_create` function. The function takes one argument, an array of name-value pairs corresponding to the elements you, as the author, want to either override, or specify that are mission specific. <sup>[2]</sup>

```sqf
private _options = [...]; // ellipsis for brevity
private _mission = [_options] call KPLIB_fnc_missions_create;
```

We will review the elements of the options in more depth in another section. For now, we will focus on a couple of overarching characteristics.

Missions may be either `USER` or _system_. All non-`USER` missions are considered _system_ by default. This is expressed by raising the `KPLIB_preset_missions_status_user` status flag upon mission creation.

Missions may also be either `SINGLETON` or _cloneable_. This is expressed by setting the `KPLIB_missions_maxChildren` counter to something _greater than zero_ (i.e. `_mission getVariable ['KPLIB_missions_maxChildren', 0] > 0`). Internally, the module framework also keeps track of a `KPLIB_missions_semaphore`, which is to say, _available number of children slots that may be cloned_ when mission start is requested (i.e. `MISSIONS_SEMAPHORE(_mission) > 0`). When the semaphore reaches zero or less, then no new missions may be started. By contrast, singleton missions are themselves started; there are no clones made of a singleton mission. Note, there is no macro for _maximum number of children_; instead we find it more convenient to simple gauge whether the mission is _singleton_, i.e `MISSIONS_SINGLETON(_mission) [BOOL]`.

Most missions, we think, whether _user_ or _system_, will be _singleton_ in nature. From time to time system missions may be _cloneable_, for instance, the _patrol_ mission pattern. These are cloneable in nature. Multiple patrols may exist; their goal is, if enemy are spotted (i.e. `BLUFOR` or `WEST` side), then additional missions may be triggered. Another example of a potentially _cloneable_ mission might be the _resistance|guerillas_ mission. One or more sectors may see this mission during the course of a campaign.

## Registering a mission

Once the mission is _created_, then you must _register_ that object with the framework using the `KPLIB_fnc_missions_register` function. The function takes one argument, the mission object itself.

```sqf
[_mission] call KPLIB_fnc_missions_register;
```

## Unregistering a mission

Clones of parent missions should be unregistered from the framework, however, this happens transparently to mission authors. This is signaled during the `TEARDOWN` state (see below) by mission authors by clearing the `STATUS` flags to `ZERO` (0) when tear down is complete. The framework responds by removing the object from the _registry_ and deleting the object.

```sqf
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_zero))];
```

Upon being _garbage collected_ (GC), the resources expressed by the `'KPLIB_missions_semaphore'` will also be reclaimed and made available for subsequent _start_ requests.

## The mission life cycle

There are four main states in which each mission exists, in order, `STANDBY`, `STARTING`, `RUNNING`, `TEARDOWN`.

### Standby

By default, missions are at rest in the `STANDBY` state. User missions await manager instruction to _start_ the mission, whereas system missions may monitor for discoverable conditions throughout the rest of the `LIBERATION` framework, i.e. `SECTORS`, etc, for conditions that would inform a _trigger condition_.

When that condition has been met, or manager instruction received, the `KPLIB_preset_missions_status_started` flag should be raised on the `'KPLIB_missions_status'` variable. This signals to the missions state machine that a transition should occur to the `STARTING` state.

```sqf
private _status = MISSIONS_STATUS(_mission);
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_started))];
```

### Starting

Upon entering the `STARTING` state, the first thing the state machine does is to _debit_ the `RESOURCES COST` associated with the mission, if any. For some missions this may be zero across the board, whereas other missions may incur some cost. Cost is specified as an option for each mission via the `'KPLIB_missions_cost'` variable, in the form, `[_supply, _ammo, _fuel, _intel]`. Alternatively, empty, or zero, may be specified, `[]`. If debit fails, then the state machine punts back into `STANDBY` state.

```sqf
private _cost = MISSIONS_COST(_mission);
```

The default stateful response is to loiter in the `STARTING` state for as long as the author deems necessary. Loitering can occur for many reasons, such as mission setup divided into one or more phase lines, this sort of thing. But this is entirely at the discretion of the mission author.

However, the goal of the author, and of the state machine, is to monitor for the `KPLIB_preset_missions_status_ready` flag having been raised. When that occurs, the state machine transitions to the `RUNNING` state.

```sqf
private _status = MISSIONS_STATUS(_mission);
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_ready))];
```

Consider, for example, the `SEARCH &amp; RESCUE` mission. This is a prime example of a mission that involves several phase lines which may be initialized during more than one pass through the `STARTING` phase line. The recipe calls for an aircraft wreck, a couple of BLUFOR aligned pilots in a CAPTIVES surrendered state, a couple of elite guardsman, one or a few slightly larger common patrol units, perhaps a transport vehicle, and sometimes one or more accompanying escort vehicles. It is perfectly fine to separate these into stages that may be initialized one per iteration of the `STARTING` phase line. In fact, we highly recommend that authors decompose these opportunities so as not to overburden the state machine, and so that other missions can see time in the game engine as well.

### Running

The RUNNING state is the state during which authors may monitor for objectives having been met one way or another, successsfully or unsuccessfully. The primary goal of the author during this stateful response is to raise one of two status flags with the state machine, either `KPLIB_preset_missions_status_success` or `KPLIB_preset_missions_status_failure`.

Additionally, missions may be configured to respond _optimistically_ or _pessimistically_. That is _to prefer success or failure_, depending on the parameters. This is expressed via the `KPLIB_param_missions_pessimistic` _CBA setting_ <sup>[3]</sup>. See also `KPLIB_fnc_missions_pessimistic` for more details, which allows authors to provide _mission specific pessimistic parameters_.

For example, the `FIRE DRILL` mission watches for player counts in proximity an FOB buildings to reach zero (0) before declaring success. However, failure means players did not evacuate that proximity in the configured time window.

Another example, `CIVILIAN INFORMANT` hands a created civilian unit object into the CAPTIVES module for watch. The ROE with the unit are the same as for any unit who may be potentially captured. The mission subscribes to the CAPTIVES module events for either `KPLIB_fnc_civinfo_onCaptivesTimerElapsed` or `KPLIB_fnc_civinfo_onUnitInterrogated`, and responds accordingly during each event handler.

As a mission author, it is entirely up to your discretion to decide how best to monitor for success and failure conditions. Once either of those two conditions has been met, then the state machine signals transition to the `TEARDOWN` state.

```sqf
private _status = MISSIONS_STATUS(_mission);
// May signal SUCCESS...
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_success))];
// ...or FAILURE...
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_failure))];
// ...which the framework sees as COMPLETE; the framework handles this aspect for you, so you focus on SUCCESS|FAILURE only
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_complete))];
```

### Teardown

`TEARDOWN` is the state during which mission authors should go about cleaning up any objects, units, assets, or other artifact that may have been associated with the mission. Just as with the `STARTING` phase line, we strongly recommend decomposing `garbage collection` opportunities according to the same or similar layered approach when the assets were garrisoned in the first place.

#### Variable nilification

The framework allows some variables to be preserved between running life cycles. Variables which may not be preserved are considered to be nilified. See notes below; we take precautions not to introduce superfluous variables. We start from the declared variables, and subtract out those variables to preserve, then nilify the rest. In this way, we think the approach is about as optimum as possible for the scenarios at hand.

|<em><b>NOTE</b></em>|
|-|
|<em>Word of caution, be extremely careful which variables you deem necessary, critical infrastructure for your authored missions. The reason being, once a variable has been set, it is always set, i.e. consumes server resources. This is true even for nilified variables, to our knowledge, since there is no way, that we know of, to actually delete a variable from an object once it has been set, short of perhaps deleting that object itself, but this is something we cannot do for purposes of the state machine life cycle.</em>|

Authors may start from the default variables to preserve, `KPLIB_preset_missions_variablesToPreserve` and extend from there. This is expressed by the mission object function, `'KPLIB_fnc_missions_getVariablesToPreserve'`, which default is simply to return the preset variable value. For most missions, the default is probably sufficient, but if there are any variables you wish to preserve between life cycles, then as author, you may specify those in addition to the strongly recommended defaults.

In the case of `FIRE DRILL`, there is nothing apart from the defaults to preserve, so we allow the framework to nilify. Whereas with `CIVILIAN INFORMANT`, we allow for the `CAPTIVES` watch service to manage the unit, and we also allow normal nilification.

## Notifications

Mission _notification_ comes in two main forms, `HINTS` or `SHOWN`. Hints are typically addressed to a specific `MISSION MANAGER` making a request to _start|abort_ a mission. Occasionally a hint will be addressed to _all listening managers_, but that is less common. Shown notifications are typically addressed to all currently logged in and alive players, and tend to coincide with the major life cycle transitions, states, etc, i.e. _starting_, _success|failure completion_, and so forth.

Out of the box, the framework provides most canned notifications for use throughout the mission life cycle. It is possible, however, for authors to override notification behavior and provide their own mission specific message formats. The `FIRE DRILL` mission leverages the canned messages pretty much throughout; whereas the `CIVILIAN INFORMANT` mission does provide an example how to override the notification behavior with mission specific formatting.

We will elaborate how to go about doing this in another section.

<sup>[1]</sup> https://community.bistudio.com/wiki/Arma_3:_Functions_Library#Adding_a_Function
<br/><sup>[2]</sup> [ellipsis](https://www.dictionary.com/browse/ellipsis), `'...'`
<br/><sup>[3]</sup> [_CBA settings_](https://cbateam.github.io/CBA_A3/docs/files/settings/fnc_addSetting-sqf.html)