<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Search View

## Search

Search views are different from other view types in that they are not used to display content.
Although they apply to a specific model, they are used to filter another view's content (usually
aggregated views; e.g., [reference/view_architectures/list](reference/view_architectures/list) and
[reference/view_architectures/graph](reference/view_architectures/graph)).

The root element of search views is `search`.

It takes no attributes.

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/search.svg :align: center * - .. code-block:: xml <search> ... </search>


## Components


Search views accept the following children elements: [field](reference/view_architectures/search/field), [filter](reference/view_architectures/search/filter), [separator](reference/view_architectures/search/separator), [group](reference/view_architectures/search/group), and [searchpanel](reference/view_architectures/search/searchpanel).

Placeholders are denoted in all caps.


### `field`: filter based on field values


The `field` element defines domains or contexts with user-provided values. When search domains are
generated, field domains are joined with each other and with filters using the **AND** operator.

```xml
<search>
    <field name="FIELD_NAME"/>
</search>
```

The `field` element can have the following attributes:

**`name`**

   :noindex:

   The name of the field to filter on.

   :requirement: Mandatory
   :type: str

**`string`**

   :noindex:

   The label of the field.

   :requirement: Optional
   :type: str
   :default: The `string` attribute of the model's field


**`operator`**

   :noindex:

   By default, fields generate domains of the form `[(name, {operator}, value)]`, where `name`
   is the field's name and `value` is the value provided by the user, possibly filtered or
   transformed (e.g., a user is expected to provide the *label* of a selection field's value, not
   the value itself).

   The `operator` attribute allows overriding the default operator, which depends on the field's
   type (e.g., `=` for float fields, but `ilike` for char fields and `child_of` for many2one).

   :requirement: Optional
   :type: str
   :default: `=`

**`filter_domain`**

   :noindex:

   The domain to use as the field's search domain, as a Python expression that evaluates to a
   [domain](reference/orm/domains).

   It  can use the `self` variable to inject the provided value in the custom domain. It can be used
   to generate significantly more flexible domains than with the `operator` attribute alone (e.g.,
   search on multiple fields at once).

   If both the `operator` and `filter_domain` attributes are provided, `filter_domain` takes
   precedence.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `[]`

**`context`**

   :noindex:

   The context to merge into the context of the view that the search view is targeting, as a Python
   expression that evaluates to a dict.

   It can contain user-provided values, which are available under the `self` variable.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `{}`

**`domain`**

   :noindex:

   The filters to apply to the completion results for fields that allow for auto-completion (e.g.,
   `~odoo.fields.Many2one`).

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `[]`

**`groups`**

   :noindex:

   The comma-separated list of user groups to whom the element is displayed. Users who do not belong
   to at least one of these groups are unable to see the element. Groups can be prefixed with the
   negative `!` operator to exclude them.

> **Example:** 

```xml
<field name="FIELD_NAME" groups="base.group_no_one,!base.group_multi_company"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`invisible`**

   :noindex:

   Whether the element is visible (`False`) or hidden (`True`), as a Python expression that
   evaluates to a bool.

> **Note:** There are two uses for the `invisible` attribute: - Usability: to avoid overloading the view and to make it easier for the user to read, depending on the content. - Technical: a field must be present (invisible is enough) in the view to be used in a Python expression.

> **Example:** 

```xml
<field name="fname_b" invisible="fname_c != 3 and fname_a == parent.fname_d"/>
<group invisible="fname_c != 4">
    <field name="fname_c"/>
    <field name="fname_d"/>
<group>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`


> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/search_field.svg :align: center * - .. code-block:: xml <search> <field name="name" string="My Custom Name"/> <field name="amount"/> <field name="currency_id"/> <field name="ref" filter_domain="[('name', 'like', self)]"/> </search>


### `filter`: create pre-defined filters


The `filter` element is used to create pre-defined filters that can be toggled in the search view.
It allows adding data to the search context *the context passed to the data view for
searching/filtering*, or appending new sections to the search filter.

```xml
<search>
    <filter string="LABEL" domain="DOMAIN"/>
</search>
```

The `filter` element can have the following attributes:

**`name`**

   :noindex:

   The technical name of the filter. It can be used to [enable it by default](reference/view_architectures/search/defaults) or as an [inheritance hook](reference/view_records/inheritance).

   :requirement: Mandatory
   :type: str

**`string`**

   :noindex:

   The label of the filter.

   :requirement: Mandatory
   :type: str

**`help`**

   :noindex:

   The tooltip displayed when hovering the filter.

   :requirement: Optional
   :type: str
   :default: `''`

**`domain`**

   :noindex:

   The domain to append to the action's domain as part of the search domain.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `[]`

**`date`**

   :noindex:

   The name of the `date` or `datetime` field to filter on.

   When used, this attribute creates a set of filters available in a sub-menu of the
   **Filters** menu. The available filters are time-dependent but not dynamic in the sense
   that their domains are evaluated at the time of the control panel instantiation.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date"/>
```

   By default, these filters contain a dropdown with different sub-filters that allow you to filter based on months, quarters and years.
   Additionally, you can create custom sub-filters that allow filtering using domains.
   These custom filters must have the following attributes: `name`, `string` and `domain`.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date">
   <filter name="create_date_last_30_days" string="Last 30 Days" domain="[('create_date', '&gt;', datetime.datetime.combine(context_today() - relativedelta(days=30), datetime.time(23, 59, 59)).to_utc())]"/>
</filter>
```

   Note that all custom filters defined this way are mutually exclusive with each other and with the other sub-filters.

   :requirement: Optional
   :type: str
   :default: `''`

**`start_month`**

   :noindex:

   The earliest month that will show up in the dropdown of a date filter, as an offset relative to the current month.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" start_month="-3"/>
```

      If the current month is February, the earliest month selectable in the dropdown will be November.

   :requirement: Optional
   :type: int
   :default: `-2`
   :scope: Filters with a non-empty `date` attribute

**`end_month`**

   :noindex:

   The latest month that will show up in the dropdown of a date filter, as an offset relative to the current month.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" end_month="2"/>
```

      If the current month is February, the latest month selectable in the dropdown will be March.

   :requirement: Optional
   :type: int
   :default: `0`
   :scope: Filters with a non-empty `date` attribute

**`start_year`**

   :noindex:

   The earliest year that will show up in the dropdown of a date filter, as an offset relative to the current year.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" start_year="-3"/>
```

      If the current year is 2024, the earliest year selectable in the dropdown will be 2021.

   :requirement: Optional
   :type: int
   :default: `-2`
   :scope: Filters with a non-empty `date` attribute

**`end_year`**

   :noindex:

   The latest year that will show up in the dropdown of a date filter, as an offset relative to the current year.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" end_year="2"/>
```

      If the current year is 2024, the latest year selectable in the dropdown will be 2025.

   :requirement: Optional
   :type: int
   :default: `0`
   :scope: Filters with a non-empty `date` attribute

**`default_period`**

   :noindex:

   The default period of the time-based filter (with a `date` attribute). It must be one of, or a
   comma-separated list of valid filter ids.

   Valid filter ids include the following:

   - `first_quarter`, `second_quarter`, `third_quarter` and `fourth_quarter`.
   - One of `month`, `month-x` and `month+x`, where `x` is a non-zero integer value between `start_month` and `end_month`.
   - One of `year`, `year-x` and `year+x`, where `x` is a non-zero integer value between `start_year` and `end_year`.
   - The `name` of any custom filter defined within the filter, prepended with `custom_`.

   The filter must be in the default set of filters activated at the view initialization.

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" default_period="year,month-1"/>
```

> **Example:** 

```xml
<filter string="Creation Date" name="filter_create_date" date="create_date" default_period="custom_create_date_last_30_days">
   <filter name="create_date_last_30_days" string="Last 30 Days" domain="[('create_date', '&gt;', datetime.datetime.combine(context_today() - relativedelta(days=30), datetime.time(23, 59, 59)).to_utc())]"/>
</filter>
```

   :requirement: Optional
   :type: str
   :default: `month`, or the closest value to the current month if unavailable
   :scope: Filters with a non-empty `date` attribute

**`invisible`**

   :noindex:

   Whether the element is visible (`False`) or hidden (`True`), as a Python expression that
   evaluates to a bool.

> **Note:** There are two uses for the `invisible` attribute: - Usability: to avoid overloading the view and to make it easier for the user to read, depending on the content. - Technical: a field must be present (invisible is enough) in the view to be used in a Python expression.

> **Example:** 

```xml
<field name="fname_b" invisible="fname_c != 3 and fname_a == parent.fname_d"/>
<group invisible="fname_c != 4">
    <field name="fname_c"/>
    <field name="fname_d"/>
<group>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`


**`groups`**

   :noindex:

   The comma-separated list of user groups to whom the element is displayed. Users who do not belong
   to at least one of these groups are unable to see the element. Groups can be prefixed with the
   negative `!` operator to exclude them.

> **Example:** 

```xml
<field name="FIELD_NAME" groups="base.group_no_one,!base.group_multi_company"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`context`**

   :noindex:

   The context merged into the action's domain to generate the search domain

   The context key `group_by` set with a field as value can be used to define a group available in
   the **Group By** menu. When the field is of type `date` or `datetime`, the filter
   generates a submenu of the **Group By** menu with the following interval options
   available: **Year**, **Quarter**, **Month**, **Week**, and
   **Day**.

> **Example:** 

```xml
<filter string="Category" name="groupby_category" context="{'group_by': 'category_id'}"/>
<filter string="Creation Date" name="groupby_create_date" context="{'group_by': 'create_date:week'}"/>
```

> **Note:** The results of `formatted_read_group` grouped on a field may be influenced by its `group_expand` attribute, allowing to display empty groups when needed. For more information, please refer to `~odoo.fields.Field`.

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `{}`

> **Caution:** Sequences of filters (without non-filters elements separating them) are treated as inclusively composited: they will be composed with `OR` rather than the usual `AND`. .. example::

```xml
<filter domain="[('state', '=', 'draft')]"/>
<filter domain="[('state', '=', 'done')]"/>
```

      Records whose `state` field is `draft` or `done` are shown.

> **Example:** 

```xml
<filter domain="[('state', '=', 'draft')]"/>
<separator/>
<filter domain="[('delay', '&lt;', 15)]"/>
```

      Records whose `state` field is `draft` **and** `delay` field is below 15.

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/search_filter.svg :align: center * - .. code-block:: xml <search> <filter string="My Custom Name" domain="[('name', 'ilike', 'AAA')]"/> <filter string="My orders" domain="[('user_id', '=', uid)]"/> <filter string="Category" context="{'group_by': 'category_id'}"/> </search>


### `separator`: separate groups of filters


The `separator` element is used to separates groups of [filters](reference/view_architectures/search/filter) in simple search views. For more complex search views,
the [group](reference/view_architectures/search/group) element is recommended.

```xml
<search>
    <FILTERS/>
    <separator/>
    <FILTERS/>
</search>
```

The `separator` element takes no attributes.


### `group`: separate groups of filters


The `group` element is used to separate groups of [filters](reference/view_architectures/search/filter) in cluttered search views. In simpler search views, it
can be substituted for the [separator](reference/view_architectures/search/group) element.

```xml
<search>
    <group>
        <FILTERS/>
    </group>
</search>
```

The `group` element takes no attributes.


### `searchpanel`: display search panels


The `searchpanel` element displays a search panel to the left of multi-records views. It allows for
quickly filtering data on the basis of given fields.

```xml
<search>
    <searchpanel>
        <FIELDS/>
    </searchpanel>
</search>
```

The `searchpanel` element accepts only `field` children elements.

The `field` element used as a child element of a `searchpanel` element can have the following
attributes:

**`name`**

   :noindex:

   The name of the field to filter on.

   :requirement: Mandatory
   :type: str

**`string`**

   :noindex:

   The label of the field.

   :requirement: Optional
   :type: str
   :default: The `string` attribute of the model's field


**`select`**

   :noindex:

   The behavior and display of the field. It can have two different values:

**`one`**

      :noindex:

      At most one value can be selected. Supported field types are `many2one` and `selection`.

**`multi`**

      :noindex:

      Several values can be selected. Supported field types are `many2one`, `many2many` and
      `selection`.

   :requirement: Optional
   :type: str
   :default: `one`

**`groups`**

   :noindex:

   The comma-separated list of user groups to whom the element is displayed. Users who do not belong
   to at least one of these groups are unable to see the element. Groups can be prefixed with the
   negative `!` operator to exclude them.

> **Example:** 

```xml
<field name="FIELD_NAME" groups="base.group_no_one,!base.group_multi_company"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`icon`**

   :noindex:

   The icon of the field.

   :requirement: Optional
   :type: str
   :default: `''`

**`color`**

   :noindex:

   The color of the field.

   :requirement: Optional
   :type: str
   :default: `''`

When the `field` element has the `select=one` attribute set, it can have the following additional
attributes:

**`hierarchize`**

   :noindex:

   Whether child categories should appear under their parent category, or at the same hierarchy
   level.

   :requirement: Optional
   :type: bool
   :default: `True`
   :scope: `~odoo.fields.Many2one` fields

**`depth`**

   :noindex:

   If set to a non zero integer, the hierarchy (if any) will be unfold up to the given level.

   :requirement: Optional
   :type: integer
   :default: `0`
   :scope: `~odoo.fields.Many2one` fields

When the `field` element has the `select=multi` attribute set, it can have the following additional
attributes:

**`enable_counters`**

   :noindex:

   Whether the record counters is computed and displayed if non-zero.

> **Tip:** This attribute exists to avoid impacting performance. Another way to address performance issues is to override the `search_panel_select_range` and `search_panel_select_multi_range` methods.

   :requirement: Optional
   :type: bool
   :default: `False`

**`expand`**

   :noindex:

   Whether categories and filters with no records should be shown.

   :requirement: Optional
   :type: bool
   :default: `False`

**`limit`**

   :noindex:

   The maximal number of values to fetch for the field. If the limit is reached, no values are
   displayed on the search panel, and an error message is shown instead. If set to 0, all values are
   fetched.

   :requirement: Optional
   :type: int
   :default: `200`

**`domain`**

   :noindex:

   The conditions that the records have to satisfy.

> **Example:** 

```xml
<searchpanel>
    <field name="department_id"/>
    <field name="manager_id" select="multi" domain="[('department_id', '=', department_id)]"/>
</searchpanel>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `[]`

**`groupby`**

   :noindex:

   The name of the field name on which values should be grouped.

   :requirement: Optional
   :type: str
   :default: `''`
   :scope: `~odoo.fields.Many2one` and `~odoo.fields.Many2many` fields


## Search defaults


Search fields and filters can be configured through the action's `context` using
`search_default_{name}` keys. For fields, the value must be the value to set to the field. For
filters, it must be a boolean value or a number.

> **Example:** With `foo`, a field, and `bar`, a filter, the following action context will search `foo` on `acro` and enable `bar` by default:

```python
{
    'search_default_foo': 'acro',
    'search_default_bar': 1
}
```

A numeric value (between 1 and 99) can be used to define the order of default *groupby* filters.

> **Example:** With `foo` and `bar`, two *groupby* filters, the following action context will first enable `bar`, then `foo`.

```python
{
    'search_default_foo': 2,
    'search_default_bar': 1
}
```