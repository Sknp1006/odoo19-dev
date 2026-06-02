<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Error management

The Odoo Exceptions module defines a few core exception types.

Those types are understood by the RPC layer. Any other exception type bubbling until the RPC layer will be treated as a 'Server error'.

*[exception][ ]*[[odoo.exceptions.]][[UserError]][(]*[[message]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L9)

:   Generic error managed by the client.

```
Typically when the user tries to do something that has no sense given the current state of a record.
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[RedirectWarning]][(]*[[message]]*, *[[action]]*, *[[button_text]]*, *[[additional_context]][[=]][[None]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L24)

:   Warning with a possibility to redirect the user instead of simply displaying the warning message.

```
Parameters

:   -   **message** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")) -- exception message and frontend modal content

    -   **action_id** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")) -- id of the action where to perform the redirection

    -   **button_text** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")) -- text to put on the button that will trigger the redirection.

    -   **additional_context** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)")) -- parameter passed to action_id. Can be used to limit a view to active_ids for example.
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[AccessDenied]][(]*[[message]][[=]][[\'Access] [Denied\']]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L39)

:   Login/password error.

```
::: 
Note

Traceback only visible in the logs.
:::

::: 
Example

When you try to log with a wrong password.
:::

[[suppress_traceback]][(][)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L56)

:   Remove the traceback, cause and context of the exception, hiding where the exception occured but keeping the exception message.

    This method must be called in all situations where we are about to print this exception to the users.

    It is OK to leave the traceback (thus to *not* call this method) if the exception is only logged in the logs, as they are only accessible by the system administrators.
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[AccessError]][(]*[[message]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L77)

:   Access rights error.

```
::: 
Example

When you try to read a record that you are not allowed to.
:::
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[CacheMiss]][(]*[[record]]*, *[[field]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L87)

:   Missing value(s) in cache.

```
::: 
Example

When you try to read a value in a flushed cache.
:::
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[MissingError]][(]*[[message]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L99)

:   Missing record(s).

```
::: 
Example

When you try to write on a deleted record.
:::
```

```
<!-- -->
```

*[exception][ ]*[[odoo.exceptions.]][[ValidationError]][(]*[[message]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/exceptions.py#L119)

:   Violation of python constraints.

```
::: 
Example

When you try to create a new user with a login which already exist in the db.
:::
```

[Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/backend/orm.rst)