<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# ORM: Recordsets

Interactions with models and records are performed through recordsets, an ordered collection of records of the same model.


> **Warning:** Contrary to what the name implies, it is currently possible for recordsets to contain duplicates. This may change in the future.


Methods defined on a model are executed on a recordset, and their [`self`] is a recordset:


```python
class AModel(models.Model):
    _name = 'a.model'
    def a_method(self):
        # self can be anything between 0 records and all records in the
        # database
        self.do_operation()
```

Iterating on a recordset will yield new sets of *a single record* ("singletons"), much like iterating on a Python string yields strings of a single characters:


```python
def do_operation(self):
    print(self) # => a.model(1, 2, 3, 4, 5)
    for record in self:
        print(record) # => a.model(1), then a.model(2), then a.model(3), ...
```

### Field access

Recordsets provide an "Active Record" interface: model fields can be read and written directly from the record as attributes.


> **Note:** When accessing non-relational fields on a recordset of potentially multiple records, use [`mapped()`]:


```
total_qty = sum(self.mapped('qty'))
```

Field values can also be accessed like dict items, which is more elegant and safer than [`getattr()`] for dynamic field names. Setting a field's value triggers an update to the database:


```
>>> record.name
Example Name
>>> record.company_id.name
Company Name
>>> record.name = "Bob"
>>> field = "name"
>>> record[field]
Bob
```

> **Warning:** Trying to read a field on multiple records will raise an error for non relational fields.


Accessing a relational field ([`Many2one`](#odoo.fields.Many2one "odoo.fields.Many2one"), [`One2many`](#odoo.fields.One2many "odoo.fields.One2many"), [`Many2many`](#odoo.fields.Many2many "odoo.fields.Many2many")) *always* returns a recordset, empty if the field is not set.


### Record cache and prefetching

Odoo maintains a cache for the fields of the records, so that not every field access issues a database request, which would be terrible for performance. The following example queries the database only for the first statement:


```
record.name             # first access reads value from database
record.name             # second access gets value from cache
```

To avoid reading one field on one record at a time, Odoo *prefetches* records and fields following some heuristics to get good performance. Once a field must be read on a given record, the ORM actually reads that field on a larger recordset, and stores the returned values in cache for later use. The prefetched recordset is usually the recordset from which the record comes by iteration. Moreover, all simple stored fields (boolean, integer, float, char, text, date, datetime, selection, many2one) are fetched altogether; they correspond to the columns of the model's table, and are fetched efficiently in the same query.

Consider the following example, where [`partners`] is a recordset of 1000 records. Without prefetching, the loop would make 2000 queries to the database. With prefetching, only one query is made:


```
for partner in partners:
    print partner.name          # first pass prefetches 'name' and 'lang'
                                # (and other fields) on all 'partners'
    print partner.lang
```

The prefetching also works on *secondary records*: when relational fields are read, their values (which are records) are subscribed for future prefetching. Accessing one of those secondary records prefetches all secondary records from the same model. This makes the following example generate only two queries, one for partners and one for countries:


```
countries = set()
for partner in partners:
    country = partner.country_id        # first pass prefetches all partners
    countries.add(country.name)         # first pass prefetches all countries
```

See also

The methods [`search_fetch()`](#odoo.models.Model.search_fetch "odoo.models.Model.search_fetch") and [`fetch()`](#odoo.models.Model.fetch "odoo.models.Model.fetch") can be used to populate the cache of records, typically in cases where the prefetching mechanism does not work well.