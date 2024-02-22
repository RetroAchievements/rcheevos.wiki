Updates a menu item in a menu created by calling [[rc_client_raintegration_rebuild_submenu]].

### Syntax

```c
void rc_client_raintegration_update_menu_item(
    rc_client_t* client,
    const rc_client_raintegration_menu_item_t* menu_item
);
```

### Parameters

`client`

The `rc_client_t` managing the RA integration.

`menu_item`

The menu item to update.

### Remarks

Normally only called when [menu item changed events](rc_client_raintegration_set_event_handler) are raised.

*Minimum version*: 11.2.0

### See also

[[rc_client_raintegration_rebuild_submenu]]

[[rc_client_raintegration_set_event_handler]]
