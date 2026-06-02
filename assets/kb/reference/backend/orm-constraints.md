<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Constraints and indexes

Similarly to fields, you can declare [`Constraint`], [`Index`] and [`UniqueIndex`]. The name of the attribute must begin with [`_`] to avoid name clashes with field names.

You can customize error messages. They can either be strings and their translation will be provided in the internal reflected constraint table. Otherwise, they can be functions that take [`(env,`]` `[`diag)`] as parameters which respectively denote the environment and psycopg diagnostics.


Example


```python
class AModel(models.Model):
    _name = 'a.model'
    _my_check = models.Constraint("CHECK (x > y)", "x > y is not true")
    _name_idx = models.Index("(last_name, first_name)")
```
