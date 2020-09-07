Gets a human-readable name for a console identifier.

### Syntax

```c
const char* rc_console_name(
    int console_id
);
```

### Parameters

`console_id`

Specifies the console for which a descriptive name should be retrieved.

For a list of known consoles, see [rconsoles.h](https://github.com/RetroAchievements/rcheevos/blob/master/include/rconsoles.h).

### Return value

The return value is a pointer to a string which can be displayed.

### Remarks

*Minimum version*: 9.0.0

### See also

[[rc_console_memory_regions]]

[[rc_error_str]]
