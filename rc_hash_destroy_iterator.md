## rc_hash_destroy_iterator

Releases resources allocated by [[rc_hash_initialize_iterator]]. 

### Syntax

```c
void rc_hash_destroy_iterator(
    struct rc_hash_iterator* iterator
);
```

### Parameters

`iterator`

Pointer to the `rc_hash_iterator` object to be destroyed.

### Remarks

*Minimum version*: 9.0.0

### See also

[[rc_hash_initialize_iterator]]

[[rc_hash_iterate]]