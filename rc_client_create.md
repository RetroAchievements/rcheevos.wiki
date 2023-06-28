Creates a new `rc_client_t` object.

### Syntax

```c
rc_client_t* rc_client_create(
    rc_client_read_memory_t read_memory_function,
    rc_client_server_call_t server_call_function
);
```

### Parameters

`read_memory_function`

Function to read memory from the emulator. More detail at [[rc_client_set_read_memory_function]].

`server_call_function`

Function to make a request to the server. The emulator must provide it's own HTTP library.

-----

### rc_client_server_call_t

```c
void (*rc_client_server_call_t)(
    const rc_api_request_t* request,
    rc_client_server_callback_t callback,
    void* callback_data,
    rc_client_t* client
);
```

`request`

Contains the URL to invoke and optional POST data to send to the URL. If POST data is not provided, a GET call should be made.

`callback`

A function to call when the response is available. It is expected that the server call will be asynchronous.

`callback_data`

Additional data to pass to `callback`.

If the server call is made asynchronously, the implementation is responsible for capturing the `callback` and `callback_data` pointers for handling the asynchronous response.

`client`

The `rc_client_t` that spawned the request.

-----

### rc_client_server_call_t

```c
void (*rc_client_server_callback_t)(
    const char* server_response_body,
    int http_status_code,
    void* callback_data
);
```

`server_response_body`

The response from the server (normally JSON).

`http_status_code`

The HTTP status code from the response (i.e. 200=OK, 403=Unauthorized)

If the response fails (i.e. timeout), it is acceptable to pass NULL for `server_response_body` and 0 for `http_status_code`. Regardless of the server call outcome, the callback must be called.

`callback_data`

The additional data passed to the `rc_client_server_call_t`.

### Remarks

The `rc_client_t` instance created by this function must be released by calling [[rc_client_destroy]].

*Minimum version*: 11.0.0

### See also

[[rc_client_destroy]]

[[rc_client_enable_logging]]

[[rc_client_set_encore_mode_enabled]]

[[rc_client_set_hardcore_enabled]]

[[rc_client_set_host]]

[[rc_client_set_read_memory_function]]

[[rc_client_set_spectator_mode_enabled]]

[[rc_client_set_unofficial_enabled]]

[[rc_client_set_userdata]]


