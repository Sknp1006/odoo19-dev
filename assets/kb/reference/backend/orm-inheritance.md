<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Inheritance and extension

Odoo provides three different mechanisms to extend models in a modular way:

-   creating a new model from an existing one, adding new information to the copy but leaving the original module as-is

-   extending models defined in other modules in-place, replacing the previous version

-   delegating some of the model's fields to records it contains

!


### Classical inheritance

When using the [`_inherit`] and [`_name`] attributes together, Odoo creates a new model using the existing one (provided via [`_inherit`]) as a base. The new model gets all the fields, methods and meta-information (defaults & al) from its base.


```python
class Inheritance0(models.Model):
    _name = 'inheritance.0'
    _description = 'Inheritance Zero'

    name = fields.Char()

    def call(self):
        return self.check("model 0")

    def check(self, s):
        return "This is  record ".format(s, self.name)

class Inheritance1(models.Model):
    _name = 'inheritance.1'
    _inherit = ['inheritance.0']
    _description = 'Inheritance One'

    def call(self):
        return self.check("model 1")
```

and using them:


```
a = env['inheritance.0'].create()
b = env['inheritance.1'].create()

a.call()
b.call()
```

will yield:

> <div>
>
> "This is model 0 record A" "This is model 1 record B"
>
> </div>

the second model has inherited from the first model's [`check`] method and its [`name`] field, but overridden the [`call`] method, as when using standard [Python inheritance](https://docs.python.org/3/tutorial/classes.html#tut-inheritance "(in Python v3.13)").


### Extension

When using [`_inherit`] but leaving out [`_name`], the new model replaces the existing one, essentially extending it in-place. This is useful to add new fields or methods to existing models (created in other modules), or to customize or reconfigure them (e.g. to change their default sort order)


```python
class Extension0(models.Model):
    _name = 'extension.0'
    _description = 'Extension zero'

    name = fields.Char(default="A")

class Extension0(models.Model):
    _inherit = 'extension.0'

    description = fields.Char(default="Extended")


record = env['extension.0'].create()
record.read()[0]
```

will yield:


    


> **Warning:** When [`_inherit`] is set to a string, then [`_name`] is set to the same value, unless [`_name`] is explicitly set.


> **Note:** It will also yield the various [automatic fields](#reference-fields-automatic) unless they've been disabled


### Delegation

The third inheritance mechanism provides more flexibility (it can be altered at runtime) but less power: using the [`_inherits`] a model *delegates* the lookup of any field not found on the current model to "children" models. The delegation is performed via [`Reference`](#odoo.fields.Reference "odoo.fields.Reference") fields automatically set up on the parent model.

The main difference is in the meaning. When using Delegation, the model **has one** instead of **is one**, turning the relationship in a composition instead of inheritance


```python
class Screen(models.Model):
    _name = 'delegation.screen'
    _description = 'Screen'

    size = fields.Float(string='Screen Size in inches')

class Keyboard(models.Model):
    _name = 'delegation.keyboard'
    _description = 'Keyboard'

    layout = fields.Char(string='Layout')

class Laptop(models.Model):
    _name = 'delegation.laptop'
    _description = 'Laptop'

    _inherits = 

    name = fields.Char(string='Name')
    maker = fields.Char(string='Maker')

    # a Laptop has a screen
    screen_id = fields.Many2one('delegation.screen', required=True, ondelete="cascade")
    # a Laptop has a keyboard
    keyboard_id = fields.Many2one('delegation.keyboard', required=True, ondelete="cascade")


record = env['delegation.laptop'].create().id,
    'keyboard_id': env['delegation.keyboard'].create().id,
})
record.size
record.layout
```

will result in:


```
13.0
'QWERTY'
```

and it's possible to write directly on the delegated field:


```
record.write()
```

> **Warning:** when using delegation inheritance, methods are *not* inherited, only fields


> **Warning:** -   [`_inherits`] is more or less implemented, avoid it if you can;

-   chained [`_inherits`] is essentially not implemented, we cannot guarantee anything on the final behavior.


### Fields Incremental Definition

A field is defined as class attribute on a model class. If the model is extended, one can also extend the field definition by redefining a field with the same name and same type on the subclass. In that case, the attributes of the field are taken from the parent class and overridden by the ones given in subclasses.

For instance, the second class below only adds a tooltip on the field [`state`]


```python
class FirstFoo(models.Model):
    state = fields.Selection([...], required=True)

class FirstFoo(models.Model):
    _inherit = ['first.foo']
    state = fields.Selection(help="Blah blah blah")

class WrongFirstFooClassName(models.Model):
    _name = 'first.foo'  # force the model name
    _inherit = ['first.foo']
    state = fields.Selection(help="Blah blah blah")
```
