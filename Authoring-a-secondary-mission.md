We will review the specifics in another section, but for now, we want to focus on the high points.

## Sidebar

We like providing your _secondary mission functions_ in terms of the `class CfgFunctions {}`, but this is beyond the scope of this page, strictly speaking. [1]

## Creating a mission

Create a mission using the `KPLIB_fnc_missions_create` function. The function takes one argument, an array of name-value pairs corresponding to the elements you, as the author, want to either override, or specify that are mission specific.

```sqf
private _options = [...]; // ellipsis [2] for brevity
private _mission = [_options] call KPLIB_fnc_missions_create;
```

We will review the elements of the options in more depth in another section. For now, we will focus on a couple of overarching characteristics.

Missions may be either `USER` or _system_. All non-`USER` missions are, by default, considered, _system_. This is expressed by raising the `KPLIB_preset_missions_status_user` status flag upon mission creation.

Missions may also be either `SINGLETON` or _cloneable_. This is expressed by setting the `KPLIB_missions_maxChildren` counter to something _greater than zero_ (i.e. `MISSIONS_MAXCHILDREN(_mission) > 0`). Internally, the module framework also keeps track of a `KPLIB_missions_semaphore`, which is to say, available number of children slots that may be cloned when mission start is requested (i.e. `MISSIONS_SEMAPHORE(_mission) > 0`). When the semaphore reaches zero or less, then no new missions may be started. By contrast, singleton missions are themselves started; there are no clones made of a singleton mission.

Most missions, we think, whether _user_ or _system_, will be _singleton_ in nature. From time to time system missions may be _cloneable_, for instance, the _patrol_ mission pattern. These are cloneable in nature. Multiple patrols may exist; their goal is, if enemy are spotted (i.e. `BLUFOR` or `WEST` side), then additional missions may be triggered. Another example of a potentially _cloneable_ mission might be the _resistance|guerillas_ mission. One or more sectors may see this mission during the course of a campaign.

## Registering a mission

Once the mission is _created_, then you must _register_ that object with the framework using the `KPLIB_fnc_missions_register` function. The function takes one argument, the mission object itself.

```sqf
[_mission] call KPLIB_fnc_missions_register;
```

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

### Running

### Teardown

[1] https://community.bistudio.com/wiki/Arma_3:_Functions_Library#Adding_a_Function
[2] [ellipsis](https://www.dictionary.com/browse/ellipsis), `'...'`
