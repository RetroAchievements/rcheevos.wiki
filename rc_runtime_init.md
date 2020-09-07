Initializes an `rc_runtime_t` object.

### Syntax

```c
void rc_runtime_init(
    rc_runtime_t* runtime
);
```

### Parameters

`runtime`

Pointer to the `rc_runtime_t` object to be initialized.

### Remarks

Must be called before activating any achievements, leaderboards, or rich presence.

*Minimum version*: 9.0.0

### See also

[[rc_runtime_destroy]]

[[rc_runtime_activate_achievement]]

[[rc_runtime_activate_lboard]]

[[rc_runtime_activate_richpresence]]

[[rc_runtime_do_frame]]