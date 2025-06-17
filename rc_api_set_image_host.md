Specifies the host to use for rapi image requests.

_**Deprecated**_: Use `avatar_url` and `badge_url` fields of API responses.

### Syntax

```c
void rc_api_set_image_host(
    const char* hostname
);
```

### Parameters

`hostname`

The base URL for rapi image requests. Default is `http://i.retroachievements.org`.

### Remarks

Primarily used when calling [[rc_api_set_host]] with a test site.

*Minimum version*: 10.0.0

### See also

[[rc_api_set_host]]