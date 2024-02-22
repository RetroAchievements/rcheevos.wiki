Activates logic associated to clicking a menu item.

### Syntax

```c
int rc_client_raintegration_activate_menu_item(
    rc_client_t* client,
    uint32_t menu_item_id
);
```

### Parameters

`client`

The `rc_client_t` managing the RA integration.

`menu_item_id`

The unique identifier of the menu item being activated.

### Returns

Non-zero if the menu item was activated. Zero if the item was not found or was disabled.

### Remarks

*Minimum version*: 11.2.0

### See also

[[rc_client_raintegration_get_menu]]
