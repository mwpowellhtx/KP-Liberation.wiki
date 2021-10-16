# The mission status flags

At core, the mission life cycle is expressed by measuring the `'KPLIB_missions_status'` flags as a key part of the state machine transition condition. They are defined as such. From a pragmatic standpoint, these are [_Bitwise flags_](https://community.bistudio.com/wiki/Category:Function_Group:_Bitwise), but the actual bits are not of concern. Rather, authors can focus on the names themselves. Descriptions read, _"Signals to the framework that the mission..."_.

|Flags|Description|
|-|-|
|KPLIB_presets_missions_status_user|...is considered a `USER` mission. Non-`USER` missions are considered _system_ by default.|
|KPLIB_presets_missions_status_standby|...is in, or should transition to, `STANDBY` state.|
|KPLIB_presets_missions_status_started|...has started, is in or should transition to `STARTING` state. This flag should be maintained for consistency throughout the framework, UI, etc.|
|KPLIB_presets_missions_status_debited|...`COST`, `'KPLIB_missions_cost'` variable, has been successfully _debited_.|
|KPLIB_presets_missions_status_ready|...is in `READY` status, or should transition to `RUNNING` state.|
|KPLIB_presets_missions_status_aborting|...may be _aborted_, transition to `TEARDOWN` state.|
|KPLIB_presets_missions_status_success|...outcome is considered _success_.|
|KPLIB_presets_missions_status_failure|...outcome is considered _failure_.|
|KPLIB_presets_missions_status_complete|...is considered _"complete"_.|
|KPLIB_presets_missions_status_tearDown|...is in, or should transition to, `TEARDOWN` state for phased _garbage collection_ (GC).|

## Macro helpers

Also, including the MISSIONS module `"defines.hpp"` file provides some compelling shorthand macros for use throughout your code.

```sqf
#include "..\..\0904_missions\defines.hpp"
// ...
_mission setVariable ['KPLIB_missions_status', STATUS_SET(_status,STATUS(_ready))];
//                                             ^^^^^^^^^^         ^^^^^^
```

Other helpers include `STATUS_UNSET`, `STATUS_CHECK`, `STATUS_NOT`, `STATUS_AND`, `STATUS_OR`, `STATUS_XOR`, all bitwise in nature, in the expected binary of unary forms.
