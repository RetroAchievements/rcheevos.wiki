Gets a human-readable string for an error code.

### Syntax

```c
const char* rc_error_str(
    int error_code
);
```

### Parameters

`error_code`

Specifies the error code for which a descriptive string should be retrieved.

### Return value

The return value is a pointer to a string which can be displayed or logged.

### Remarks

*Minimum version*: 9.0.0
