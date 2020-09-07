Deactivates a leaderboard previously loaded into the runtime by [[rc_runtime_activate_lboard]].

### Syntax

```c
void rc_runtime_deactivate_lboard(
    rc_runtime_t* runtime,
    unsigned id
);
```

### Parameters

`runtime`

Pointer to the runtime object that contains the achievement trigger reference.

`id`

The unique identifier of the leaderboard to be deactivated.

### Remarks

Deactivating a leaderboard removes the leaderboard definition from the runtime. It will not automatically reactivate without being redefined by [[rc_runtime_activate_lboard]].

Deactivating a leaderboard releases the memory associated to the leaderboard. Any references to the leaderboard returned by [[rc_runtime_get_lboard]] are invalid after deactivating it.

*Minimum version*: 9.0.0

### See also

[[rc_runtime_activate_lboard]]

[[rc_runtime_get_lboard]]

[[rc_runtime_do_frame]]

[[rc_runtime_destroy]]