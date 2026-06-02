<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Method decorators

[[odoo.api.]][[autovacuum]][(]*[[method]][[:]][ ][[C]]*[)] [[→] [[C]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L295)

:   Decorate a method so that it is called by the daily vacuum cron job (model [`ir.autovacuum`]). This is typically used for garbage-collection-like tasks that do not deserve a specific cron job.

```
A return value can be a tuple (done, remaining) which have simular meaning as in [`_commit_progress()`](actions.html#odoo.addons.base.models.ir_cron.IrCron._commit_progress "odoo.addons.base.models.ir_cron.IrCron._commit_progress").
```

```
<!-- -->
```

[[odoo.api.]][[constrains]][(]*[[\*]][[args]]*[)] [[→] [[Decorator]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L88)

:   Decorate a constraint checker.

```python
Each argument must be a field name used in the check:

::: 
::: highlight
    @api.constrains('name', 'description')
    def _check_description(self):
        for record in self:
            if record.name == record.description:
                raise ValidationError("Fields name and description must be different")
:::
:::

Invoked on the records on which one of the named fields has been modified.

Should raise [`ValidationError`](#odoo.exceptions.ValidationError "odoo.exceptions.ValidationError") if the validation failed.

::: 
Warning

[`@constrains`] only supports simple field names, dotted names (fields of relational fields e.g. [`partner_id.customer`]) are not supported and will be ignored.

[`@constrains`] will be triggered only if the declared fields in the decorated method are included in the [`create`] or [`write`] call. It implies that fields not present in a view will not trigger a call during a record creation. A override of [`create`] is necessary to make sure a constraint will always be triggered (e.g. to test the absence of value).
:::

One may also pass a single function as argument. In that case, the field names are given by calling the function with a model instance.
```

```
<!-- -->
```

[[odoo.api.]][[depends]][(]*[[\*]][[args]]*[)] [[→] [[Decorator]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L244)

:   Return a decorator that specifies the field dependencies of a "compute" method (for new-style function fields). Each argument must be a string that consists in a dot-separated sequence of field names:

```python
::: 
::: highlight
    pname = fields.Char(compute='_compute_pname')

    @api.depends('partner_id.name', 'partner_id.is_company')
    def _compute_pname(self):
        for record in self:
            if record.partner_id.is_company:
                record.pname = (record.partner_id.name or "").upper()
            else:
                record.pname = record.partner_id.name
:::
:::

One may also pass a single function as argument. In that case, the dependencies are given by calling the function with the field's model.
```

```
<!-- -->
```

[[odoo.api.]][[depends_context]][(]*[[\*]][[args]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*[)] [[→] [[Decorator]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L269)

:   Return a decorator that specifies the context dependencies of a non-stored "compute" method. Each argument is a key in the context's dictionary:

```python
::: 
::: highlight
    price = fields.Float(compute='_compute_product_price')

    @api.depends_context('pricelist')
    def _compute_product_price(self):
        for product in self:
            if product.env.context.get('pricelist'):
                pricelist = self.env['product.pricelist'].browse(product.env.context['pricelist'])
            else:
                pricelist = self.env['product.pricelist'].get_default_pricelist()
            product.price = pricelist._get_products_price(product).get(product.id, 0.0)
:::
:::

All dependencies must be hashable. The following keys have special support:

-   [`company`] (value in context or current company id),

-   [`uid`] (current user id and superuser flag),

-   [`active_test`] (value in env.context or value in field.context).
```

```
<!-- -->
```

[[odoo.api.]][[model]][(]*[[method]][[:]][ ][[C]]*[)] [[→] [[C]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L309)

:   Decorate a record-style method where [`self`] is a recordset, but its contents is not relevant, only the model is. Such a method:

```python
::: 
::: highlight
    @api.model
    def method(self, args):
        ...
:::
:::
```

```
<!-- -->
```

[[odoo.api.]][[model_create_multi]][(]*[[method]][[:]][ ][[Callable][][[\]]][[,]][ ][T][[\]]]]*[)] [[→] [[Callable][][ ][[\|]][ ][ValuesType][[\]]][[,]][ ][T][[\]]]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L353)

:   Decorate a method that takes a list of dictionaries and creates multiple records. The method may be called with either a single dict or a list of dicts:

```
::: 
::: highlight
    record = model.create(vals)
    records = model.create([vals, ...])
:::
:::
```

```
<!-- -->
```

[[odoo.api.]][[onchange]][(]*[[\*]][[args]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*[)] [[→] [[Decorator]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L185)

:   Return a decorator to decorate an onchange method for given fields.

```python
In the form views where the field appears, the method will be called when one of the given fields is modified. The method is invoked on a pseudo-record that contains the values present in the form. Field assignments on that record are automatically sent back to the client.

Each argument must be a field name:

::: 
::: highlight
    @api.onchange('partner_id')
    def _onchange_partner(self):
        self.message = "Dear %s" % (self.partner_id.name or "")
:::
:::

::: 
::: highlight
    return ,
    }
:::
:::

If the type is set to notification, the warning will be displayed in a notification. Otherwise it will be displayed in a dialog as default.

::: 
Warning

[`@onchange`] only supports simple field names, dotted names (fields of relational fields e.g. [`partner_id.tz`]) are not supported and will be ignored
:::

::: 
Danger

Since [`@onchange`] returns a recordset of pseudo-records, calling any one of the CRUD methods ([`create()`], [`read()`], [`write()`], [`unlink()`]) on the aforementioned recordset is undefined behaviour, as they potentially do not exist in the database yet.

Instead, simply set the record's field like shown in the example above or call the [`update()`] method.
:::

::: 
Warning

It is not possible for a [`one2many`] or [`many2many`] field to modify itself via onchange. This is a webclient limitation - see [#2693](https://github.com/odoo/odoo/issues/2693).
:::
```

```
<!-- -->
```

[[odoo.api.]][[ondelete]][(]*[[\*]]*, *[[at_uninstall]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")]*[)] [[→] [[Decorator]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L126)

:   Mark a method to be executed during [`unlink()`].

```python
The goal of this decorator is to allow client-side errors when unlinking records if, from a business point of view, it does not make sense to delete such records. For instance, a user should not be able to delete a validated sales order.

While this could be implemented by simply overriding the method [`unlink`] on the model, it has the drawback of not being compatible with module uninstallation. When uninstalling the module, the override could raise user errors, but we shouldn't care because the module is being uninstalled, and thus **all** records related to the module should be removed anyway.

This means that by overriding [`unlink`], there is a big chance that some tables/records may remain as leftover data from the uninstalled module. This leaves the database in an inconsistent state. Moreover, there is a risk of conflicts if the module is ever reinstalled on that database.

Methods decorated with [`@ondelete`] should raise an error following some conditions, and by convention, the method should be named either [`_unlink_if_<condition>`] or [`_unlink_except_<not_condition>`].

::: 
::: highlight
    @api.ondelete(at_uninstall=False)
    def _unlink_if_user_inactive(self):
        if any(user.active for user in self):
            raise UserError("Can't delete an active user!")

    # same as above but with _unlink_except_* as method name
    @api.ondelete(at_uninstall=False)
    def _unlink_except_active_user(self):
        if any(user.active for user in self):
            raise UserError("Can't delete an active user!")
:::
:::

Parameters

:   **at_uninstall** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")) -- Whether the decorated method should be called if the module that implements said method is being uninstalled. Should almost always be [`False`], so that module uninstallation does not trigger those errors.

::: 
Danger

The parameter [`at_uninstall`] should only be set to [`True`] if the check you are implementing also applies when uninstalling the module.

For instance, it doesn't matter if when uninstalling [`sale`], validated sales orders are being deleted because all data pertaining to [`sale`] should be deleted anyway, in that case [`at_uninstall`] should be set to [`False`].

However, it makes sense to prevent the removal of the default language if no other languages are installed, since deleting the default language will break a lot of basic behavior. In this case, [`at_uninstall`] should be set to [`True`].
:::
```

```
<!-- -->
```

[[odoo.api.]][[private]][(]*[[method]][[:]][ ][[C]]*[)] [[→] [[C]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L324)

:   Decorate a record-style method to indicate that the method cannot be called using RPC. Example:

```python
::: 
::: highlight
    @api.private
    def method(self, args):
        ...
:::
:::

If you have business methods that should not be called over RPC, you should prefix them with "\_". This decorator may be used in case of existing public methods that become non-RPC callable or for ORM methods.
```

## Environment

*[class][ ]*[[odoo.api.]][[Environment]][(]*[[cr]][[:]][ ][[odoo.sql_db.BaseCursor]]*, *[[uid]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")]*, *[[context]][[:]][ ][[dict](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)")]*, *[[su]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[False]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L40)

:   The environment stores various contextual data used by the ORM:

```
-   [`cr`]: the current database cursor (for database queries);

-   [`uid`]: the current user id (for access rights checks);

-   [`context`]: the current context dictionary (arbitrary metadata);

-   [`su`]: whether in superuser mode.

It provides access to the registry by implementing a mapping from model names to models. It also holds a cache for records, and a data structure to manage recomputations.


>>> records.env
<Environment object ...>
>>> records.env.uid
3
>>> records.env.user
res.user(3)
>>> records.env.cr
<Cursor object ...>
```

When creating a recordset from an other recordset, the environment is inherited. The environment can be used to get an empty recordset in an other model, and query that model:


```
>>> self.env['res.partner']
res.partner()
>>> self.env['res.partner'].search([('is_company', '=', True), ('customer', '=', True)])
res.partner(7, 18, 12, 14, 17, 19, 8, 31, 26, 16, 13, 20, 30, 22, 29, 15, 23, 28, 74)
```

Some lazy properties are available to access the environment (contextual) data:

[[Environment.]][[lang]]

:   Return the current language code.

```
<!-- -->
```

[[Environment.]][[user]]

:   Return the current user (as an instance).

```
Returns

:   current user - sudoed

Return type

:   [`res.users`]` `[`record`]
```

```
<!-- -->
```

[[Environment.]][[company]]

:   Return the current company (as an instance).

```
If not specified in the context ([`allowed_company_ids`]), fallback on current user main company.

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- invalid or unauthorized [`allowed_company_ids`] context key content.

Returns

:   current company (default=\`self.user.company_id\`), with the current environment

Return type

:   [`res.company`]` `[`record`]

::: 
Warning

No sanity checks applied in sudo mode! When in sudo mode, a user can access any company, even if not in his allowed companies.

This allows to trigger inter-company modifications, even if the current user doesn't have access to the targeted company.
:::
```

```
<!-- -->
```

[[Environment.]][[companies]]

:   Return a recordset of the enabled companies by the user.

```
If not specified in the context([`allowed_company_ids`]), fallback on current user companies.

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- invalid or unauthorized [`allowed_company_ids`] context key content.

Returns

:   current companies (default=\`self.user.company_ids\`), with the current environment

Return type

:   [`res.company`]` `[`recordset`]

::: 
Warning

No sanity checks applied in sudo mode ! When in sudo mode, a user can access any company, even if not in his allowed companies.

This allows to trigger inter-company modifications, even if the current user doesn't have access to the targeted company.
:::
```

### Useful environment methods

[[Environment.]][[ref]][(]*[[xml_id]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*, *[[raise_if_not_found]][[:]][ ][[typing.Literal][]][ ][[=]][ ][[True]]*[)] [[→] [[BaseModel]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L158)\
[[Environment.]][[ref]][(]*[[xml_id]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*, *[[raise_if_not_found]][[:]][ ][[typing.Literal][]]*[)] [[→] [[BaseModel][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]]

:   Return the record corresponding to the given [`xml_id`].

```
Parameters

:   -   **xml_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")) -- record xml_id, under the format [`<module.id>`]

    -   **raise_if_not_found** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")) -- whether the method should raise if record is not found

Returns

:   Found record or None

Raises

:   [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError "(in Python v3.13)") -- if record wasn't found and [`raise_if_not_found`] is True
```

```
<!-- -->
```

[[Environment.]][[is_superuser]][(][)] [[→] [[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L178)

:   Return whether the environment is in superuser mode.

```
<!-- -->
```

[[Environment.]][[is_admin]][(][)] [[→] [[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L182)

:   Return whether the current user has group "Access Rights", or is in superuser mode.

```
<!-- -->
```

[[Environment.]][[is_system]][(][)] [[→] [[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L187)

:   Return whether the current user has group "Settings", or is in superuser mode.

```
<!-- -->
```

[[Environment.]][[execute_query]][(]*[[query]][[:]][ ][[odoo.tools.sql.SQL](#odoo.tools.SQL "odoo.tools.sql.SQL")]*[)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L527)

:   Execute the given query, fetch its result and it as a list of tuples (or an empty list if no result to fetch). The method automatically flushes all the fields in the metadata of the query.


### Altering the environment

[[Model.]][[with_context]][(]*[[ctx]][[:]][ ][[dict](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)")[][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[/]]*, *[[\*\*]][[overrides]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6018)

:   Return a new version of this recordset attached to an extended context.

```
The extended context is either the provided [`context`] in which [`overrides`] are merged or the *current* context in which [`overrides`] are merged e.g.:

::: 
::: highlight
    # current context is 
    r2 = records.with_context(, key2=True)
    # -> r2.env.context is 
    r2 = records.with_context(key2=True)
    # -> r2.env.context is 
:::
:::
```

```
<!-- -->
```

[[Model.]][[with_user]][(]*[[user]][[:]][ ][[BaseModel](#odoo.models.BaseModel "odoo.models.BaseModel")[ ][[\|]][ ][IdType]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5978)

:   Return a new version of this recordset attached to the given user, in non-superuser mode, unless [`user`] is the superuser (by convention, the superuser is always in superuser mode.)

```
<!-- -->
```

[[Model.]][[with_company]][(]*[[company]][[:]][ ][[BaseModel](#odoo.models.BaseModel "odoo.models.BaseModel")[ ][[\|]][ ][IdType]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5988)

:   Return a new version of this recordset with a modified context, such that:

```
::: 
::: highlight
    result.env.company = company
    result.env.companies = self.env.companies | company
:::
:::

::: 
Warning

When using an unauthorized company for current user, accessing the company(ies) on the environment may trigger an AccessError if not done in a sudoed environment.
:::
```

```
<!-- -->
```

[[Model.]][[with_env]][(]*[[env]][[:]][ ][[Environment]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5942)

:   Return a new version of this recordset attached to the provided environment.

```
::: 
Note

The returned recordset has the same prefetch object as [`self`].
:::
```

```
<!-- -->
```

[[Model.]][[sudo]][(]*[[flag]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[True]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5951)

:   Return a new version of this recordset with superuser mode enabled or disabled, depending on [`flag`]. The superuser mode does not change the current user, and simply bypasses access rights checks.

```
::: 
Warning

Using [`sudo`] could cause data access to cross the boundaries of record rules, possibly mixing records that are meant to be isolated (e.g. records from different companies in multi-company environments).

It may lead to un-intuitive results in methods which select one record among many - for example getting the default company, or selecting a Bill of Materials.
:::

::: 
Note

The returned recordset has the same prefetch object as [`self`].
:::
```

### SQL Execution

The [`cr`] attribute on environments is the cursor for the current database transaction and allows executing SQL directly, either for queries which are difficult to express using the ORM (e.g. complex joins) or for performance reasons:


```python
self.env.cr.execute("some_sql", params)
```

> **Warning:** Executing raw SQL bypasses the ORM and, by consequent, Odoo security rules. Please make sure your queries are sanitized when using user input and prefer using ORM utilities if you don't really need to use SQL queries.


The recommended way to build SQL queries is to use the wrapper object

*[class][ ]*[[odoo.tools.]][[SQL]][(]*[[code]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][SQL]][ ][[=]][ ][[\'\']]*, *[[/]]*, *[[\*]][[args]]*, *[[to_flush]][[:]][ ][[Field][ ][[\|]][ ][Iterable][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[\*\*]][[kwargs]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/tools/sql.py#L46)

:   An object that wraps SQL code with its parameters, like:

```
::: 
::: highlight
    sql = SQL("UPDATE TABLE foo SET a = %s, b = %s", 'hello', 42)
    cr.execute(sql)
:::
:::

The code is given as a [`%`]-format string, and supports either positional arguments (with [`%s`]) or named arguments (with [`%(name)s`]). The arguments are meant to be merged into the code using the [`%`] formatting operator. Note that the character [`%`] must always be escaped (as [`%%`]), even if the code does not have parameters, like in [`SQL("foo`]` `[`LIKE`]` `[`'a%%'")`].

The SQL wrapper is designed to be composable: the arguments can be either actual parameters, or SQL objects themselves:

::: 
::: highlight
    sql = SQL(
        "UPDATE TABLE %s SET %s",
        SQL.identifier(tablename),
        SQL("%s = %s", SQL.identifier(columnname), value),
    )
:::
:::

The combined SQL code is given by [`sql.code`], while the corresponding combined parameters are given by the list [`sql.params`]. This allows to combine any number of SQL terms without having to separately combine their parameters, which can be tedious, bug-prone, and is the main downside of [`psycopg2.sql`]` `[`<https://www.psycopg.org/docs/sql.html>`].

The second purpose of the wrapper is to discourage SQL injections. Indeed, if [`code`] is a string literal (not a dynamic string), then the SQL object made with [`code`] is guaranteed to be safe, provided the SQL objects within its parameters are themselves safe.

The wrapper may also contain some metadata [`to_flush`]. If not [`None`], its value is a field which the SQL code depends on. The metadata of a wrapper and its parts can be accessed by the iterator [`sql.to_flush`].

[[join]][(]*[[args]][[:]][ ][[Iterable]]*[)] [[→] [[SQL](#odoo.tools.SQL "odoo.tools.SQL")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/tools/sql.py#L178)

:   Join SQL objects or parameters with [`self`] as a separator.

*[classmethod][ ]*[[identifier]][(]*[[name]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*, *[[subname]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[to_flush]][[:]][ ][[Field][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[SQL](#odoo.tools.SQL "odoo.tools.SQL")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/tools/sql.py#L194)

:   Return an SQL object that represents an identifier.
```

One important thing to know about models is that they don't necessarily perform database updates right away. Indeed, for performance reasons, the framework delays the recomputation of fields after modifying records. And some database updates are delayed, too. Therefore, before querying the database, one has to make sure that it contains the relevant data for the query. This operation is called *flushing* and performs the expected database updates.


Example


```python
# make sure that 'partner_id' is up-to-date in database
self.env['model'].flush_model(['partner_id'])

self.env.cr.execute(SQL("SELECT id FROM model WHERE partner_id IN %s", ids))
ids = [row[0] for row in self.env.cr.fetchall()]
```

Before every SQL query, one has to flush the data needed for that query. There are three levels for flushing, each with its own API. One can flush either everything, all the records of a model, or some specific records. Because delaying updates improves performance in general, we recommend to be *specific* when flushing.

[[Environment.]][[flush_all]][(][)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L380)

:   Flush all pending computations and updates to the database.

```
<!-- -->
```

[[Model.]][[flush_model]][(]*[[fnames]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6350)

:   Process the pending computations and database updates on [`self`]'s model. When the parameter is given, the method guarantees that at least the given fields are flushed to the database. More fields can be flushed, though.

```
Parameters

:   **fnames** -- optional iterable of field names to flush
```

```
<!-- -->
```

[[Model.]][[flush_recordset]][(]*[[fnames]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6364)

:   Process the pending computations and database updates on the records [`self`]. When the parameter is given, the method guarantees that at least the given fields on records [`self`] are flushed to the database. More fields and records can be flushed, though.

```
Parameters

:   **fnames** -- optional iterable of field names to flush
```

Because models use the same cursor and the [`Environment`](#odoo.api.Environment "odoo.api.Environment") holds various caches, these caches must be invalidated when *altering* the database in raw SQL, or further uses of models may become incoherent. It is necessary to clear caches when using [`CREATE`], [`UPDATE`] or [`DELETE`] in SQL, but not [`SELECT`] (which simply reads the database).


Example


```python
# make sure 'state' is up-to-date in database
self.env['model'].flush_model(['state'])

self.env.cr.execute("UPDATE model SET state=%s WHERE state=%s", ['new', 'old'])

# invalidate 'state' from the cache
self.env['model'].invalidate_model(['state'])
```

Just like flushing, one can invalidate either the whole cache, the cache of all the records of a model, or the cache of specific records. One can even invalidate specific fields on some records or all records of a model. As the cache improves performance in general, we recommend to be *specific* when invalidating.

[[Environment.]][[invalidate_all]][(]*[[flush]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[True]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/environments.py#L357)

:   Invalidate the cache of all records.

```
Parameters

:   **flush** -- whether pending updates should be flushed before invalidation. It is [`True`] by default, which ensures cache consistency. Do not use this parameter unless you know what you are doing.
```

```
<!-- -->
```

[[Model.]][[invalidate_model]][(]*[[fnames]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[flush]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[True]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6706)

:   Invalidate the cache of all records of [`self`]'s model, when the cached values no longer correspond to the database values. If the parameter is given, only the given fields are invalidated from cache.

```
Parameters

:   -   **fnames** -- optional iterable of field names to invalidate

    -   **flush** -- whether pending updates should be flushed before invalidation. It is [`True`] by default, which ensures cache consistency. Do not use this parameter unless you know what you are doing.
```

```
<!-- -->
```

[[Model.]][[invalidate_recordset]][(]*[[fnames]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[flush]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[True]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6721)

:   Invalidate the cache of the records in [`self`], when the cached values no longer correspond to the database values. If the parameter is given, only the given fields on [`self`] are invalidated from cache.

```
Parameters

:   -   **fnames** -- optional iterable of field names to invalidate

    -   **flush** -- whether pending updates should be flushed before invalidation. It is [`True`] by default, which ensures cache consistency. Do not use this parameter unless you know what you are doing.
```

The methods above keep the caches and the database consistent with each other. However, if computed field dependencies have been modified in the database, one has to inform the models for the computed fields to be recomputed. The only thing the framework needs to know is *what* fields have changed on *which* records.


Example


```python
# make sure 'state' is up-to-date in database
self.env['model'].flush_model(['state'])

# use the RETURNING clause to retrieve which rows have changed
self.env.cr.execute("UPDATE model SET state=%s WHERE state=%s RETURNING id", ['new', 'old'])
ids = [row[0] for row in self.env.cr.fetchall()]

# invalidate the cache, and notify the update to the framework
records = self.env['model'].browse(ids)
records.invalidate_recordset(['state'])
records.modified(['state'])
```

One has to figure out which records have been modified. There are many ways to do this, possibly involving extra SQL queries. In the example above, we take advantage of the [`RETURNING`] clause of PostgreSQL to retrieve the information without an extra query. After making the cache consistent by invalidation, invoke the method [`modified`] on the modified records with the fields that have been updated.

[[Model.]][[modified]][(]*[[fnames]][[:]][ ][[Collection][]]*, *[[create]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[False]]*, *[[before]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[False]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6753)

:   Notify that fields will be or have been modified on [`self`]. This invalidates the cache where necessary, and prepares the recomputation of dependent stored fields.

```
Parameters

:   -   **fnames** -- iterable of field names modified on records [`self`]

    -   **create** -- whether called in the context of record creation

    -   **before** -- whether called before modifying records [`self`]
```
