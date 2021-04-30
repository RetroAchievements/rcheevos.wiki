Updates the runtime for a single frame of emulation.

### Syntax

```c
void rc_runtime_do_frame(
    rc_runtime_t* runtime,
    rc_runtime_event_handler_t event_handler,
    rc_peek_t peek,
    void* ud,
    lua_State* L
);
```

### Parameters

`runtime`

Pointer to the `rc_runtime_t` object to be processed.

`event_handler`

Pointer to a function that will be called for each `rc_runtime_event_t` raised for the current frame.

`peek`

Pointer to a function that will be called to read memory from the emulator.

`ud`

Caller provided data to pass to the `peek` function.

`L` **(NOT USED)**

A pointer to a `lua_State` that contains the LUA functions needed by the runtime. May be NULL if the triggers do not use LUA functions.

### Remarks

Must be called once for each frame of emulation.

*Minimum version*: 9.0.0

### See also

[[rc_runtime_init]]

[[rc_runtime_destroy]]

-----

### rc_runtime_event_t

Defines a structure to be passed to the `event_handler` function passed to `rc_runtime_do_frame`.

```c
typedef struct rc_runtime_event_t {
  unsigned id;
  int value;
  char type;
}
rc_runtime_event_t;
```

`id`

The unique identifier of the record associated to the event.

`value`

The current value of the leaderboard associated to leaderboard events.

`type`

The type of event.
| Event Type | Description |
| ---------- | ----------- |
| RC_RUNTIME_EVENT_ACHIEVEMENT_TRIGGERED | The requirements for the achievement have been met. |
| RC_RUNTIME_EVENT_ACHIEVEMENT_PRIMED³ | All non-trigger conditions on a challenge achievement have been met indicating the challenge has begun. If the challenge is not completed successfully, an RC_RUNTIME_EVENT_ACHIEVEMENT_ACTIVATED event will be raised for the achievement. |
| RC_RUNTIME_EVENT_ACHIEVEMENT_ACTIVATED¹ | The achievement is applicable to trigger. Raised when transitioning from "waiting", "paused", or "primed" to "active". |
| RC_RUNTIME_EVENT_ACHIEVEMENT_PAUSED² | The core condition or all alt conditions of the achievement are paused. |
| RC_RUNTIME_EVENT_ACHIEVEMENT_RESET² | One or more reset conditions has caused all hit counts on the achievement to be reset. |
| RC_RUNTIME_EVENT_LBOARD_STARTED | A leaderboard attempt has started. |
| RC_RUNTIME_EVENT_LBOARD_TRIGGERED | A leaderboard attempt has been completed. |
| RC_RUNTIME_EVENT_LBOARD_CANCELED | A leaderboard attempt has failed. |
| RC_RUNTIME_EVENT_LBOARD_UPDATED | The value being tracked by the leaderboard has changed. |

¹ This event only really needs to be handled if RC_RUNTIME_EVENT_ACHIEVEMENT_PRIMED causes an on-screen indicator to be displayed.

² These events are used by the toolkit for debugging. Most clients won't need to respond to them.

³ This event may fire more than once for a given achievement. It is raised whenever the state changes to PRIMED, which may also occur when a PRIMED achievement transitions to PAUSED and back. The challenge indicator should remain on-screen while the achievement is PAUSED. It should only be removed when the achievement is ACTIVATED (no longer primed) or TRIGGERED. It should also be removed if the achievement is manually deactivated via a call to [[rc_runtime_deactivate_achievement]]