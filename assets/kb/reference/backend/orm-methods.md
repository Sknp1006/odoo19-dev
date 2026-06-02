<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Common ORM methods

### Create/Update

[[Model.]][[create]][(]*[[vals_list]][[:]][ ][[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/decorators.py#L4610)

:   Create new records for the model.

```
The new records are initialized using the values from the list of dicts [`vals_list`], and if necessary those from [`default_get()`](#odoo.models.Model.default_get "odoo.models.Model.default_get").

Parameters

:   **vals_list** --

    values for the model's fields, as a list of dictionaries:

    ::: 
    ::: highlight
        [, ...]
    :::
    :::

    For backward compatibility, [`vals_list`] may be a dictionary. It is treated as a singleton list [`[vals]`], and a single record is returned.

    see [`write()`](#odoo.models.Model.write "odoo.models.Model.write") for details

Returns

:   the created records

Raises

:   -   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if the current user is not allowed to create records of the specified model

    -   [**ValidationError**](#odoo.exceptions.ValidationError "odoo.exceptions.ValidationError") -- if user tries to enter invalid value for a selection field

    -   [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError "(in Python v3.13)") -- if a field name specified in the create values does not exist.

    -   [**UserError**](#odoo.exceptions.UserError "odoo.exceptions.UserError") -- if a loop would be created in a hierarchy of objects a result of the operation (such as setting an object as its own parent)
```

```
<!-- -->
```

[[Model.]][[copy]][(]*[[default]][[:]][ ][[ValuesType][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5528)

:   Duplicate record [`self`] updating it with default values.

```
Parameters

:   **default** -- dictionary of field values to override in the original values of the copied record, e.g: [`]` `[`overridden_value,`]` `[`...}`]

Returns

:   new records
```

```
<!-- -->
```

[[Model.]][[default_get]][(]*[[fields]][[:]][ ][[Sequence][]]*[)] [[→] [[ValuesType]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1270)

:   Return default values for the fields in [`fields_list`]. Default values are determined by the context, user defaults, user fallbacks and the model itself.

```
Parameters

:   **fields** -- names of field whose default is requested

Returns

:   a dictionary mapping field names to their corresponding default values, if they have a default value.

::: 
Note

Unrequested defaults won't be considered, there is no need to return a value for fields whose names are not in [`fields_list`].
:::
```

```
<!-- -->
```

[[Model.]][[name_create]][(]*[[name]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")]*[)] [[→] [[Union][][[,]][ ][Literal][][[\]]]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1492)

:   Create a new record by calling [`create()`](#odoo.models.Model.create "odoo.models.Model.create") with only one value provided: the display name of the new record.

```
The new record will be initialized with any default values applicable to this model, or provided through the context. The usual behavior of [`create()`](#odoo.models.Model.create "odoo.models.Model.create") applies.

Parameters

:   **name** -- display name of the record to create

Returns

:   the (id, display_name) pair value of the created record
```

```
<!-- -->
```

[[Model.]][[write]][(]*[[vals]][[:]][ ][[ValuesType]]*[)] [[→] [[typing.Literal][]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L4334)

:   Update all records in [`self`] with the provided values.

```
Parameters

:   **vals** -- fields to update and the value to set on them

Raises

:   -   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to modify the specified records/fields

    -   [**ValidationError**](#odoo.exceptions.ValidationError "odoo.exceptions.ValidationError") -- if invalid values are specified for selection fields

    -   [**UserError**](#odoo.exceptions.UserError "odoo.exceptions.UserError") -- if a loop would be created in a hierarchy of objects a result of the operation (such as setting an object as its own parent)

-   For numeric fields ([`Integer`](#odoo.fields.Integer "odoo.fields.Integer"), [`Float`](#odoo.fields.Float "odoo.fields.Float")) the value should be of the corresponding type

-   For [`Boolean`](#odoo.fields.Boolean "odoo.fields.Boolean"), the value should be a [`bool`](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")

-   For [`Selection`](#odoo.fields.Selection "odoo.fields.Selection"), the value should match the selection values (generally [`str`](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"), sometimes [`int`](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"))

-   For [`Many2one`](#odoo.fields.Many2one "odoo.fields.Many2one"), the value should be the database identifier of the record to set

-   The expected value of a [`One2many`](#odoo.fields.One2many "odoo.fields.One2many") or [`Many2many`](#odoo.fields.Many2many "odoo.fields.Many2many") relational field is a list of [`Command`](#odoo.fields.Command "odoo.fields.Command") that manipulate the relation the implement. There are a total of 7 commands: [`create()`](#odoo.fields.Command.create "odoo.fields.Command.create"), [`update()`](#odoo.fields.Command.update "odoo.fields.Command.update"), [`delete()`](#odoo.fields.Command.delete "odoo.fields.Command.delete"), [`unlink()`](#odoo.fields.Command.unlink "odoo.fields.Command.unlink"), [`link()`](#odoo.fields.Command.link "odoo.fields.Command.link"), [`clear()`](#odoo.fields.Command.clear "odoo.fields.Command.clear"), and [`set()`](#odoo.fields.Command.set "odoo.fields.Command.set").

-   For [`Date`](#odoo.fields.Date "odoo.fields.Date") and [`~odoo.fields.Datetime`], the value should be either a date(time), or a string.

    ::: 
    Warning

    If a string is provided for Date(time) fields, it must be UTC-only and formatted according to [`odoo.tools.misc.DEFAULT_SERVER_DATE_FORMAT`] and [`odoo.tools.misc.DEFAULT_SERVER_DATETIME_FORMAT`]
    :::

-   Other non-relational fields use a string for value
```

### Search/Read

[[Model.]][[browse]][(]*[[ids]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")[ ][[\|]][ ][typing.Iterable](https://docs.python.org/3/library/typing.html#typing.Iterable "(in Python v3.13)")[]][ ][[=]][ ][[()]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5880)

:   Return a recordset for the ids provided as parameter in the current environment.

```python
::: 
::: highlight
    self.browse([7, 18, 12])
    res.partner(7, 18, 12)
:::
:::
```

```
<!-- -->
```

[[Model.]][[search]][(]*[[domain]][[:]][ ][[DomainType]]*, *[[offset]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")][ ][[=]][ ][[0]]*, *[[limit]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[order]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1361)

:   Search for the records that satisfy the given [`domain`] [search domain](#reference-orm-domains).

```
Parameters

:   -   **domain** -- [A search domain](#reference-orm-domains). Use an empty list to match all records.

    -   **offset** -- number of results to ignore (default: none)

    -   **limit** -- maximum number of records to return (default: all)

    -   **order** -- sort string

Returns

:   at most [`limit`] records matching the search criteria

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to access requested information

This is a high-level method, which should not be overridden. Its actual implementation is done by method [`_search()`].
```

```
<!-- -->
```

[[Model.]][[search_count]][(]*[[domain]][[:]][ ][[DomainType]]*, *[[limit]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1345)

:   Return the number of records in the current model matching [the provided domain](#reference-orm-domains).

```
Parameters

:   -   **domain** -- [A search domain](#reference-orm-domains). Use an empty list to match all records.

    -   **limit** -- maximum number of record to count (upperbound) (default: all)

This is a high-level method, which should not be overridden. Its actual implementation is done by method [`_search()`].
```

```
<!-- -->
```

[[Model.]][[search_fetch]][(]*[[domain]][[:]][ ][[DomainType]]*, *[[field_names]][[:]][ ][[Sequence][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[offset]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")][ ][[=]][ ][[0]]*, *[[limit]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[order]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1380)

:   Search for the records that satisfy the given [`domain`] [search domain](#reference-orm-domains), and fetch the given fields to the cache. This method is like a combination of methods [`search()`](#odoo.models.Model.search "odoo.models.Model.search") and [`fetch()`](#odoo.models.Model.fetch "odoo.models.Model.fetch"), but it performs both tasks with a minimal number of SQL queries.

```
Parameters

:   -   **domain** -- [A search domain](#reference-orm-domains). Use an empty list to match all records.

    -   **field_names** -- a collection of field names to fetch, or [`None`] for all accessible fields marked with [`prefetch=True`]

    -   **offset** -- number of results to ignore (default: none)

    -   **limit** -- maximum number of records to return (default: all)

    -   **order** -- sort string

Returns

:   at most [`limit`] records matching the search criteria

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to access requested information
```

```
<!-- -->
```

[[Model.]][[name_search]][(]*[[name]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")][ ][[=]][ ][[\'\']]*, *[[domain]][[:]][ ][[DomainType][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[operator]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")][ ][[=]][ ][[\'ilike\']]*, *[[limit]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")][ ][[=]][ ][[100]]*[)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[][[\]]]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1512)

:   Search for records that have a display name matching the given [`name`] pattern when compared with the given [`operator`], while also matching the optional search domain ([`domain`]).

```
This is used for example to provide suggestions based on a partial value for a relational field. Should usually behave as the reverse of [`display_name`], but that is not guaranteed.

This method is equivalent to calling [`search()`](#odoo.models.Model.search "odoo.models.Model.search") with a search domain based on [`display_name`] and mapping id and display_name on the resulting search.

Parameters

:   -   **name** -- the name pattern to match

    -   **domain** -- search domain (see [`search()`](#odoo.models.Model.search "odoo.models.Model.search") for syntax), specifying further restrictions

    -   **operator** -- domain operator for matching [`name`], such as [`'like'`] or [`'='`].

    -   **limit** -- max number of records to return

Returns

:   list of pairs [`(id,`]` `[`display_name)`] for all matching records.
```

```
<!-- -->
```

[[Model.]][[fetch]][(]*[[field_names]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L3774)

:   Make sure the given fields are in memory for the records in [`self`], by fetching what is necessary from the database. Non-stored fields are mostly ignored, except for their stored dependencies. This method should be called to optimize code.

```
Parameters

:   **field_names** -- a collection of field names to fetch, or [`None`] for all accessible fields marked with [`prefetch=True`]

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to access requested information

This method is implemented thanks to methods [`_search()`] and [`_fetch_query()`], and should not be overridden.
```

```
<!-- -->
```

[[Model.]][[read]][(]*[[fields]][[:]][ ][[Sequence][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[load]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")][ ][[=]][ ][[\'\_classic_read\']]*[)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L3468)

:   Read the requested fields for the records in [`self`], and return their values as a list of dicts.

```
Parameters

:   -   **fields** -- field names to return (default is all fields)

    -   **load** -- loading mode, currently the only option is to set to [`None`] to avoid loading the [`display_name`] of m2o fields

Returns

:   a list of dictionaries mapping field names to their values, with one dictionary per record

Raises

:   -   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to access requested information

    -   [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError "(in Python v3.13)") -- if a requested field does not exist

This is a high-level method that is not supposed to be overridden. In order to modify how fields are read from database, see methods [`_fetch_query()`] and [`_read_format()`].
```

```
<!-- -->
```

[[Model.]][[\_read_group]][(]*[[domain]][[:]][ ][[DomainType]]*, *[[groupby]][[:]][ ][[Sequence][]][ ][[=]][ ][[()]]*, *[[aggregates]][[:]][ ][[Sequence][]][ ][[=]][ ][[()]]*, *[[having]][[:]][ ][[DomainType]][ ][[=]][ ][[()]]*, *[[offset]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")][ ][[=]][ ][[0]]*, *[[limit]][[:]][ ][[int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[order]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L1860)

:   Get fields aggregations specified by [`aggregates`] grouped by the given [`groupby`] fields where record are filtered by the [`domain`].

```
Parameters

:   -   **domain** -- [A search domain](#reference-orm-domains). Use an empty list to match all records.

    -   **groupby** -- list of groupby descriptions by which the records will be grouped. A groupby description is either a field (then it will be grouped by that field) or a string [`'field:granularity'`]. Right now, the only supported granularities are [`'day'`], [`'week'`], [`'month'`], [`'quarter'`] or [`'year'`], and they only make sense for date/datetime fields. Additionally integer date parts are also supported: [`'year_number'`], [`'quarter_number'`], [`'month_number'`], [`'iso_week_number'`], [`'day_of_year'`], [`'day_of_month'`], 'day_of_week', 'hour_number', 'minute_number' and 'second_number'.

    -   **aggregates** -- list of aggregates specification. Each element is [`'field:agg'`] (aggregate field with aggregation function [`'agg'`]). The possible aggregation functions are the ones provided by [PostgreSQL](https://www.postgresql.org/docs/current/static/functions-aggregate.html), [`'count_distinct'`] with the expected meaning and [`'recordset'`] to act like [`'array_agg'`] converted into a recordset.

    -   **having** -- A domain where the valid "fields" are the aggregates.

    -   **offset** -- optional number of groups to skip

    -   **limit** -- optional max number of groups to return

    -   **order** -- optional [`order`]` `[`by`] specification, for overriding the natural sort ordering of the groups, see also [`search()`](#odoo.models.Model.search "odoo.models.Model.search").

Returns

:   list of tuples containing in the order the groups values and aggregates values (flatten): [`[(groupby_1_value,`]` `[`...`]` `[`,`]` `[`aggregate_1_value_aggregate,`]` `[`...),`]` `[`...]`]. If group is related field, the value of it will be a recordset (with a correct prefetch set).

Raises

:   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if user is not allowed to access requested information
```

#### Fields

[[Model.]][[fields_get]][(]*[[allfields]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[attributes]][[:]][ ][[Collection][][ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*[)] [[→] [[dict](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L3342)

:   Return the definition of each field.

```
The returned value is a dictionary (indexed by field name) of dictionaries. The \_inherits'd fields are included. The string, help, and selection (if present) attributes are translated.

Parameters

:   -   **allfields** -- fields to document, all if empty or not provided

    -   **attributes** -- attributes to return for each field, all if empty or not provided

Returns

:   dictionary mapping field names to a dictionary mapping attributes to values.
```

#### Search domains

A search domain is a first-order logical predicate used for filtering and searching recordsets. You combine simple conditions on a field expression with logical operators.

[`Domain`] can be used as a builder for domains.


```
# simple condition domains
d1 = Domain('name', '=', 'abc')
d2 = Domain('phone', 'like', '7620')

# combine domains
d3 = d1 & d2  # and
d4 = d1 | d2  # or
d5 = ~d1      # not

# combine and parse multiple domains (any iterable of domains)
Domain.AND([d1, d2, d3, ...])
Domain.OR([d4, d5, ...])

# constants
Domain.TRUE   # true domain
Domain.FALSE  # false domain
```

A domain can be a simple condition [`(field_expr,`]` `[`operator,`]` `[`value)`] where:

-   

```
[`field_expr`] ([`str`])

:   a field name of the current model, or a relationship traversal through a [`Many2one`](#odoo.fields.Many2one "odoo.fields.Many2one") using dot-notation e.g. [`'street'`] or [`'partner_id.country'`]. If the field is a date(time) field, you can also specify a part of the date using [`'field_name.granularity'`]. The supported granularities are [`'year_number'`], [`'quarter_number'`], [`'month_number'`], [`'iso_week_number'`], [`'day_of_week'`], [`'day_of_month'`], [`'day_of_year'`], [`'hour_number'`], [`'minute_number'`], [`'second_number'`]. They all use an integer as value.
```

-   

```
[`operator`] ([`str`])

:   an operator used to compare the [`field_expr`] with the [`value`]. Valid operators are:

    [`=`]

    :   equals to

    [`!=`]

    :   not equals to

    [`>`]

    :   greater than

    [`>=`]

    :   greater than or equal to

    [`<`]

    :   less than

    [`<=`]

    :   less than or equal to

    [`=?`]

    :   unset or equals to (returns true if [`value`] is either [`None`] or [`False`], otherwise behaves like [`=`])

    [`=like`] (and [`not`]` `[`=like`])

    :   matches [`field_expr`] against the [`value`] pattern. An underscore [`_`] in the pattern stands for (matches) any single character; a percent sign [`%`] matches any string of zero or more characters.

    [`like`] (and [`not`]` `[`like`])

    :   matches [`field_expr`] against the [`%value%`] pattern. Similar to [`=like`] but wraps [`value`] with '%' before matching

    [`ilike`] (and [`not`]` `[`ilike`])

    :   case insensitive [`like`]

    [`=ilike`] (and [`not`]` `[`=ilike`])

    :   case insensitive [`=like`]

    [`in`] (and [`not`]` `[`in`])

    :   is equal to any of the items from [`value`], [`value`] should be a collection of items

    [`child_of`]

    :   is a child (descendant) of a [`value`] record (value can be either one item or a list of items).

        Takes the semantics of the model into account (i.e following the relationship field named by [`_parent_name`]).

    [`parent_of`]

    :   is a parent (ascendant) of a [`value`] record (value can be either one item or a list of items).

        Takes the semantics of the model into account (i.e following the relationship field named by [`_parent_name`]).

    [`any`] (and [`not`]` `[`any`])

    :   matches if any record in the relationship traversal through [`field_expr`] ([`Many2one`](#odoo.fields.Many2one "odoo.fields.Many2one"), [`One2many`](#odoo.fields.One2many "odoo.fields.One2many"), or [`Many2many`](#odoo.fields.Many2many "odoo.fields.Many2many")) satisfies the provided domain [`value`]. The [`field_expr`] should be a field name.

    [`any!`] (and [`not`]` `[`any!`])

    :   like [`any`], but bypasses access checks.
```

-   

```
[`value`]

:   variable type, must be comparable (through [`operator`]) to the named field.
```

Example

To search for partners named *ABC*, with a phone or mobile number containing *7620*:


```
Domain('name', '=', 'ABC') & (
  Domain('phone', 'ilike', '7620') | Domain('mobile', 'ilike', '7620')
)
```

To search sales orders to invoice that have at least one line with a product that is out of stock:


```
Domain('invoice_status', '=', 'to invoice') \
  & Domain('order_line', 'any', Domain('product_id.qty_available', '<=', 0))
```

To search for all partners born in the month of February:


```
Domain('birthday.month_number', '=', 2)
```

[`Domain`] can be used to serialize the domain as a [`list`] of simple conditions represented by 3-item [`tuple`] (or a [`list`]). Such a serialized form may be sometimes faster to read or write. Domain conditions can be combined using logical operators in a *prefix* notation. You can combine 2 domains using [`'&'`] (AND), [`'|'`] (OR) and you can negate 1 using [`'!'`] (NOT).


```
# parse a domain (from list to Domain)
domain = Domain([('name', '=', 'abc'), ('phone', 'like', '7620')])

# serialize domain as a list (from Domain to list)
domain_list = list(domain)
# will output:
# ['&', ('name', '=', 'abc'), ('phone', 'like', '7620')]
```

[[Domain.]][[iter_conditions]][(][)] [[→] [[Iterable][]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/domains.py#L395)

:   Yield simple conditions of the domain

```
<!-- -->
```

[[Domain.]][[map_conditions]][(]*[[function]][[:]][ ][[Callable][][[,]][ ][Domain][[\]]]]*[)] [[→] [[Domain]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/domains.py#L399)

:   Map a function to each condition and return the combined result

```
<!-- -->
```

[[Domain.]][[optimize]][(]*[[model]][[:]][ ][[BaseModel](#odoo.models.BaseModel "odoo.models.BaseModel")]*[)] [[→] [[Domain]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/domains.py#L417)

:   Perform optimizations of the node given a model.

```
It is a pre-processing step to rewrite the domain into a logically equivalent domain that is a more canonical representation of the predicate. Multiple conditions can be merged together.

It applies basic optimizations only. Those are transaction-independent; they only depend on the model's fields definitions. No model-specific override is used, and the resulting domain may be reused in another transaction without semantic impact. The model's fields are used to validate conditions and apply type-dependent optimizations. This optimization level may be useful to simplify a domain that is sent to the client-side, thereby reducing its payload/complexity.
```

```
<!-- -->
```

[[Domain.]][[validate]][(]*[[model]][[:]][ ][[BaseModel](#odoo.models.BaseModel "odoo.models.BaseModel")]*[)] [[→] [[None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/domains.py#L403)

:   Validates that the current domain is correct or raises an exception


#### Dynamic time values

In the context of search domains, for [date and datetime fields](#reference-fields-date), the value can be a moment relative to *now* in the timezone of the user. A simple language is provided to specify these dates. It is a space-separated string of terms. The first term is optional and is "today" (at midnight) or "now". Then, each term starts with "+" (add), "-" (subtract) or "=" (set), followed by an integer and date unit or a lower-case weekday.

The date units are: "d" (days), "w" (weeks), "m" (months), "y" (years), "H" (hours), "M" (minutes), "S" (seconds). For weekdays, "+" and "-" mean next and previous weekday (unless we are already in that weekday) and "=" means in current week starting on Monday. When setting a date, the lower-units (hours, minutes and seconds) are set to 0.


Example


```
Domain('some_date', '<', 'now')  # now
Domain('some_date', '<', 'today')  # today at midnight
Domain('some_date', '<', '-3d +1H')  # now - 3 days + 1 hour
Domain('some_date', '<', '=3H')  # today at 3:00:00
Domain('some_date', '<', '=5d')  # 5th day of current month at midnight
Domain('some_date', '<', '=1m')  # January, same day of month at midnight
Domain('some_date', '>=', '=monday -1w')  # Monday of the previous week
```

### Unlink

[[Model.]][[unlink]][(][)] [[→] [[Literal][]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L4194)

:   Delete the records in [`self`].

```
Raises

:   -   [**AccessError**](#odoo.exceptions.AccessError "odoo.exceptions.AccessError") -- if the user is not allowed to delete all the given records

    -   [**UserError**](#odoo.exceptions.UserError "odoo.exceptions.UserError") -- if the record is default property for other records
```

### Record(set) information

[[Model.]][[ids]]

:   Return the list of actual record ids corresponding to [`self`].

```
<!-- -->
```

[[odoo.models.]][[env]]

:   Returns the environment of the given recordset.

```
Type

:   [`Environment`](#odoo.api.Environment "odoo.api.Environment")
```

```
<!-- -->
```

[[Model.]][[exists]][(][)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5542)

:   The subset of records in [`self`] that exist. It can be used as a test on records:

```
::: 
::: highlight
    if record.exists():
        ...
:::
:::

By convention, new records are returned as existing.
```

```
<!-- -->
```

[[Model.]][[ensure_one]][(][)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L5928)

:   Verify that the current recordset holds a single record.

```
Raises

:   **odoo.exceptions.ValueError** -- [`len(self)`]` `[`!=`]` `[`1`]
```

```
<!-- -->
```

[[Model.]][[get_metadata]][(][)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L3944)

:   Return some metadata about the given records.

```
Returns

:   list of ownership dictionaries for each requested record with the following keys:

    -   id: object id

    -   create_uid: user who created the record

    -   create_date: date when the record was created

    -   write_uid: last user who changed the record

    -   write_date: date of the last change to the record

    -   xmlid: XML ID to use to refer to this record (if there is one), in format [`module.name`]

    -   xmlids: list of dict with xmlid in format [`module.name`], and noupdate as boolean

    -   noupdate: A boolean telling if the record will be updated or not
```

### Operations

Recordsets are immutable, but sets of the same model can be combined using various set operations, returning new recordsets.

-   [`record`]` `[`in`]` `[`set`] returns whether [`record`] (which must be a 1-element recordset) is present in [`set`]. [`record`]` `[`not`]` `[`in`]` `[`set`] is the inverse operation

-   [`set1`]` `[`<=`]` `[`set2`] and [`set1`]` `[`<`]` `[`set2`] return whether [`set1`] is a subset of [`set2`] (resp. strict)

-   [`set1`]` `[`>=`]` `[`set2`] and [`set1`]` `[`>`]` `[`set2`] return whether [`set1`] is a superset of [`set2`] (resp. strict)

-   [`set1`]` `[`|`]` `[`set2`] returns the union of the two recordsets, a new recordset containing all records present in either source

-   [`set1`]` `[`&`]` `[`set2`] returns the intersection of two recordsets, a new recordset containing only records present in both sources

-   [`set1`]` `[`-`]` `[`set2`] returns a new recordset containing only records of [`set1`] which are *not* in [`set2`]

Recordsets are iterable so the usual Python tools are available for transformation ([`map()`](https://docs.python.org/3/library/functions.html#map "(in Python v3.13)"), [`sorted()`](https://docs.python.org/3/library/functions.html#sorted "(in Python v3.13)"), [`ifilter()`], ...) however these return either a [`list`](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)") or an [iterator](https://docs.python.org/3/glossary.html#term-iterator "(in Python v3.13)"), removing the ability to call methods on their result, or to use set operations.

Recordsets therefore provide the following operations returning recordsets themselves (when possible):


#### Filter

[[Model.]][[filtered]][(]*[[func]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][Callable][][[,]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[[\]]][ ][[\|]][ ][Domain]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6183)

:   Return the records in [`self`] satisfying [`func`].

```
Parameters

:   **func** -- a function, Domain or a dot-separated sequence of field names

Returns

:   recordset of records satisfying func, may be empty.

::: 
::: highlight
    # only keep records whose company is the current user's
    records.filtered(lambda r: r.company_id == user.company_id)

    # only keep records whose partner is a company
    records.filtered("partner_id.is_company")
:::
:::
```

```
<!-- -->
```

[[Model.]][[filtered_domain]][(]*[[domain]][[:]][ ][[DomainType]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6249)

:   Return the records in [`self`] satisfying the domain and keeping the same order.

```
Parameters

:   **domain** -- [A search domain](#reference-orm-domains).
```

#### Map

[[Model.]][[mapped]][(]*[[func]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][Callable][][[,]][ ][T][[\]]]]*[)] [[→] [[list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[ ][[\|]][ ][BaseModel](#odoo.models.BaseModel "odoo.models.BaseModel")]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6125)

:   Apply [`func`] on all records in [`self`], and return the result as a list or a recordset (if [`func`] return recordsets). In the latter case, the order of the returned recordset is arbitrary.

```
Parameters

:   **func** -- a function or a dot-separated sequence of field names

Returns

:   self if func is falsy, result of func applied to all [`self`] records.

::: 
::: highlight
    # returns a list of summing two fields for each record in the set
    records.mapped(lambda r: r.field1 + r.field2)
:::
:::

The provided function can be a string to get field values:

::: 
::: highlight
    # returns a list of names
    records.mapped('name')

    # returns a recordset of partners
    records.mapped('partner_id')

    # returns the union of all partner banks, with duplicates removed
    records.mapped('partner_id.bank_ids')
:::
:::
```

> **Note:** Since V13, multi-relational field access is supported and works like a mapped call:


```
records.partner_id  # == records.mapped('partner_id')
records.partner_id.bank_ids  # == records.mapped('partner_id.bank_ids')
records.partner_id.mapped('name')  # == records.mapped('partner_id.name')
```

#### Sort

[[Model.]][[sorted]][(]*[[key]][[:]][ ][[Callable][][[,]][ ][typing.Any][[\]]][ ][[\|]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")][ ][[=]][ ][[None]]*, *[[reverse]][[:]][ ][[bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")][ ][[=]][ ][[False]]*[)] [[→] [[Self]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6260)

:   Return the recordset [`self`] ordered by [`key`].

```
Parameters

:   -   **key** --

        It can be either of:

        -   a function of one argument that returns a comparison key for each record

        -   a string representing a comma-separated list of field names with optional NULLS (FIRST\|LAST), and (ASC\|DESC) directions

        -   [`None`], in which case records are ordered according the default model's order

    -   **reverse** -- if [`True`], return the result in reverse order

::: 
::: highlight
    # sort records by name
    records.sorted(key=lambda r: r.name)
    # sort records by name in descending order, then by id
    records.sorted('name DESC, id')
    # sort records using default order
    records.sorted()
:::
:::
```

#### Grouping

[[Model.]][[grouped]][(]*[[key]][[:]][ ][[str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][Callable][][[,]][ ][T][[\]]]]*[)] [[→] [[dict](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)")[]]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L6223)

:   Eagerly groups the records of [`self`] by the [`key`], returning a dict from the [`key`]'s result to recordsets. All the resulting recordsets are guaranteed to be part of the same prefetch-set.

```
Provides a convenience method to partition existing recordsets without the overhead of a [`_read_group()`](#odoo.models.Model._read_group "odoo.models.Model._read_group"), but performs no aggregation.

::: 
Note

unlike [`itertools.groupby()`](https://docs.python.org/3/library/itertools.html#itertools.groupby "(in Python v3.13)"), does not care about input ordering, however the tradeoff is that it can not be lazy
:::

Parameters

:   **key** -- either a callable from a [`Model`](#odoo.models.Model "odoo.models.Model") to a (hashable) value, or a field name. In the latter case, it is equivalent to [`itemgetter(key)`] (aka the named field's value)
```
