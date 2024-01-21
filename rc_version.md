Gets a numeric value for the current rcheevos version

### Syntax

```c
uint32_t rc_version(void);
```

### Parameters

### Return value

The return value is a numeric representation of the current version as defined by this macro:
```
#define RCHEEVOS_MAKE_VERSION(major, minor, patch) (major * 1000000 + minor * 1000 + patch)
```
So 11.1.0 would return 11001000

### Remarks

*Minimum version*: 11.1.0
