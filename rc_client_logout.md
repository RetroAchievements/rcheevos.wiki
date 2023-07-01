Resets the client state such that the user is no longer logged in.

### Syntax

```c
void rc_client_logout(
    rc_client_t* client
);
```

### Parameters

`client`

The `rc_client_t` instance to log out of.

### Remarks

Also unloads the current game (if any).

*Minimum version*: 11.0.0

### See also

[[rc_client_begin_login_with_password]]

[[rc_client_begin_login_with_token]]
