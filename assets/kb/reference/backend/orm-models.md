<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Models

Model fields are defined as attributes on the model itself:


```python
from odoo import models, fields
class AModel(models.Model):
    _name = 'a.model.name'

    field1 = fields.Char()
```

> **Warning:** this means you cannot define a field and a method with the same name, the last one will silently overwrite the former ones.


By default, the field's label (user-visible name) is a capitalized version of the field name, this can be overridden with the [`string`] parameter.


```
field2 = fields.Integer(string="Field Label")
```

For the list of field types and parameters, see [the fields reference](#reference-fields).

Default values are defined as parameters on fields, either as a value:


```
name = fields.Char(default="a value")
```

or as a function called to compute the default value, which should return that value:


```python
def _default_name(self):
    return self.get_value()

name = fields.Char(default=lambda self: self._default_name())
```

API

*[class][ ]*[[odoo.models.]][[BaseModel]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L334)

:   Base class for Odoo models.

```
Odoo models are created by inheriting one of the following:

-   [`Model`](#odoo.models.Model "odoo.models.Model") for regular database-persisted models

-   [`TransientModel`](#odoo.models.TransientModel "odoo.models.TransientModel") for temporary data, stored in the database but automatically vacuumed every so often

-   [`AbstractModel`](#odoo.models.AbstractModel "odoo.models.AbstractModel") for abstract super classes meant to be shared by multiple inheriting models

The system automatically instantiates every model once per database. Those instances represent the available models on each database, and depend on which modules are installed on that database. The actual class of each instance is built from the Python classes that create and inherit from the corresponding model.

Every model instance is a "recordset", i.e., an ordered collection of records of the model. Recordsets are returned by methods like [`browse()`](#odoo.models.Model.browse "odoo.models.Model.browse"), [`search()`](#odoo.models.Model.search "odoo.models.Model.search"), or field accesses. Records have no explicit representation: a record is represented as a recordset of one record.

To create a class that should not be instantiated, the [`_register`](#odoo.models.BaseModel._register "odoo.models.BaseModel._register") attribute may be set to False.

[[\_auto]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][False]*

:   Whether a database table should be created. If set to [`False`], override [`init()`] to create the database table.

    Automatically defaults to [`True`] for abstract models.

    ::: 
    Tip

    To create a model without any table, inherit from [`AbstractModel`](#odoo.models.AbstractModel "odoo.models.AbstractModel").
    :::

[[\_log_access]]

:   Whether the ORM should automatically generate and update the [Access Log fields](#reference-fields-automatic-log-access).

    Defaults to whatever value was set for [`_auto`](#odoo.models.BaseModel._auto "odoo.models.BaseModel._auto").

[[\_table]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[=]][ ][\'\']*

:   SQL table name used by model if [`_auto`](#odoo.models.BaseModel._auto "odoo.models.BaseModel._auto")

[[\_register]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][False]*

:   registry visibility

[[\_abstract]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][True]*

:   Whether the model is *abstract*.

    ::: 
    See also

    [`AbstractModel`](#odoo.models.AbstractModel "odoo.models.AbstractModel")
    :::

[[\_transient]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][False]*

:   Whether the model is *transient*.

    ::: 
    See also

    [`TransientModel`](#odoo.models.TransientModel "odoo.models.TransientModel")
    :::

[[\_name]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[=]][ ][None]*

:   the model name (in dot-notation, module namespace)

[[\_description]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")[ ][[=]][ ][None]*

:   the model's informal name

[[\_inherit]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")[][ ][[\|]][ ][tuple](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)")[][ ][[=]][ ][()]*

:   Python-inherited models:

    Type

    :   [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)") or [list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)")([str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")) or [tuple](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)")([str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"))

    ::: 
    Note

    -   If [`_name`](#odoo.models.BaseModel._name "odoo.models.BaseModel._name") is set, name(s) of parent models to inherit from

    -   If [`_name`](#odoo.models.BaseModel._name "odoo.models.BaseModel._name") is unset, name of a single model to extend in-place
    :::

[[\_inherits]]*[[:]][ ][frozendict][][ ][[=]][ ][]*

:   dictionary  mapping the \_name of the parent business objects to the names of the corresponding foreign key fields to use:

    ::: 
    ::: highlight
        _inherits = 
    :::
    :::

    implements composition-based inheritance: the new model exposes all the fields of the inherited models but stores none of them: the values themselves remain stored on the linked record.

    ::: 
    Warning

    if multiple fields with the same name are defined in the [`_inherits`]-ed models, the inherited field will correspond to the last one (in the inherits list order).
    :::

[[\_rec_name]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[\|]][ ][None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)")[ ][[=]][ ][None]*

:   field to use for labeling records, default: [`name`]

[[\_order]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[=]][ ][\'id\']*

:   default order field for searching results

[[\_check_company_auto]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][False]*

:   On write and create, call [`_check_company`] to ensure companies consistency on the relational fields having [`check_company=True`] as attribute.

[[\_parent_name]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[=]][ ][\'parent_id\']*

:   the many2one field used as parent field

[[\_parent_store]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][False]*

:   set to True to compute parent_path field.

    Alongside a [`parent_path`](#odoo.models.Model.parent_path "odoo.models.Model.parent_path") field, sets up an indexed storage of the tree structure of records, to enable faster hierarchical queries on the records of the current model using the [`child_of`] and [`parent_of`] domain operators.

[[\_fold_name]]*[[:]][ ][str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)")[ ][[=]][ ][\'fold\']*

:   field to determine folded groups in kanban views
```

### AbstractModel

[[odoo.models.]][[AbstractModel]][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L334)

:   alias of [`odoo.orm.models.BaseModel`](#odoo.models.BaseModel "odoo.orm.models.BaseModel")


### Model

*[class][ ]*[[odoo.models.]][[Model]][(]*[[env]][[:]][ ][[Environment]]*, *[[ids]][[:]][ ][[tuple](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)")[]]*, *[[prefetch_ids]][[:]][ ][[Reversible][]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models.py#L7046)

:   Main super-class for regular database-persisted Odoo models.

```python
Odoo models are created by inheriting from this class:

::: 
::: highlight
    class ResUsers(Model):
        ...
:::
:::

The system will later instantiate the class once per database (on which the class' module is installed).

[[\_auto]]*[[:]][ ][bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)")[ ][[=]][ ][True]*

:   Whether a database table should be created. If set to [`False`], override [`init()`] to create the database table.

    Automatically defaults to [`True`] for abstract models.

    ::: 
    Tip

    To create a model without any table, inherit from [`AbstractModel`](#odoo.models.AbstractModel "odoo.models.AbstractModel").
    :::

[[\_abstract]]*[[:]][ ][typing.Literal][][ ][[=]][ ][False]*

:   Whether the model is *abstract*.

    ::: 
    See also

    [`AbstractModel`](#odoo.models.AbstractModel "odoo.models.AbstractModel")
    :::
```

### TransientModel

*[class][ ]*[[odoo.models.]][[TransientModel]][(]*[[env]][[:]][ ][[Environment]]*, *[[ids]][[:]][ ][[tuple](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)")[]]*, *[[prefetch_ids]][[:]][ ][[Reversible][]]*[)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models_transient.py#L10)

:   Model super-class for transient records, meant to be temporarily persistent, and regularly vacuum-cleaned.

```
A TransientModel has a simplified access rights management, all users can create new records, and may only access the records they created. The superuser has unrestricted access to all TransientModel records.

[[\_transient_max_count]]*[ ][[=]][ ][0]*

:   maximum number of transient records, unlimited if [`0`]

[[\_transient_max_hours]]*[ ][[=]][ ][1.0]*

:   maximum idle lifetime (in hours), unlimited if [`0`]

[[\_transient_vacuum]][(][)][[]](https://github.com/odoo/odoo/blob/19.0/odoo/orm/models_transient.py#L29)

:   Clean the transient records.

    This unlinks old records from the transient model tables whenever the [`_transient_max_count`](#odoo.models.TransientModel._transient_max_count "odoo.models.TransientModel._transient_max_count") or [`_transient_max_hours`](#odoo.models.TransientModel._transient_max_hours "odoo.models.TransientModel._transient_max_hours") conditions (if any) are reached.

    Actual cleaning will happen only once every 5 minutes. This means this method can be called frequently (e.g. whenever a new record is created).

    Example with both max_hours and max_count active:

    Suppose max_hours = 0.2 (aka 12 minutes), max_count = 20, there are 55 rows in the table, 10 created/changed in the last 5 minutes, an additional 12 created/changed between 5 and 10 minutes ago, the rest created/changed more than 12 minutes ago.

    -   age based vacuum will leave the 22 rows created/changed in the last 12 minutes

    -   count based vacuum will wipe out another 12 rows. Not just 2, otherwise each addition would immediately cause the maximum to be reached again.

    -   the 10 rows that have been created/changed the last 5 minutes will NOT be deleted
```
