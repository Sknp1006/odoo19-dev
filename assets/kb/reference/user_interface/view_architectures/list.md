<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# List View

## List

The root element of list views is `list` (the previous name was `tree`).

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list.svg :align: center * - .. code-block:: xml <list> ... </list>


## Root attributes


Optional attributes can be added to the root element `list` to customize the view.

**`string`**

   :noindex:

   The view title. It is displayed only if you open an action that has no name and whose target is
   `new` (opening a dialog).

   :requirement: Optional
   :type: str
   :default: `''`


**`create`**

   :noindex:

   Disable/enable record creation on the view.

   :requirement: Optional
   :type: bool
   :default: `True`


**`edit`**

   :noindex:

   Disable/enable record edition on the view.

   :requirement: Optional
   :type: bool
   :default: `True`


**`delete`**

   :noindex:

   Disable/enable record deletion on the view through the **Action** dropdown.

   :requirement: Optional
   :type: bool
   :default: `True`


**`import`**

   :noindex:

   Disable/enable record import from data on the view.

   :requirement: Optional
   :type: bool
   :default: `True`

**`export_xlsx`**

   :noindex:

   Disable/enable record export to data on the view.

   :requirement: Optional
   :type: bool
   :default: `True`

**`editable`**

   :noindex:

   Make the view's records editable in-place, and allow creating new records from a row of the list.
   It can have two different values:

**`top`**

      :noindex:

      New records are created from the top of the list.

**`bottom`**

      :noindex:

      New records are created from the bottom of the list.

   The architecture for the inline [form](reference/view_architectures/form) view is derived
   from the list view. Most attributes valid on a form view's fields and buttons are thus accepted
   by list views, although they may not have any meaning if the list view is non-editable.

> **Important:** This behavior is disabled if the `edit` attribute is set to `False`.

   :requirement: Optional
   :type: str
   :default: `''`

**`multi_edit`**

   :noindex:

   Activate the multi-editing feature that allows updating a field to the same value for multiple
   records at once.

   It accepts only the value `'1'`.

   :requirement: Optional
   :type: str
   :default: `''`

**`open_form_view`**

   :noindex:

   Display a button at the end of each row to open the record in a form view.

   It has no effect if the view is non-editable.

   :requirement: Optional
   :type: bool
   :default: `False`

**`default_group_by`**

   :noindex:

   The name of the field on which the records should be grouped by default if no grouping is
   specified via the action or the current [search](reference/view_architectures/search).

   :requirement: Optional
   :type: str
   :default: `''`


**`default_order`**

   :noindex:

   A comma-separated list of fields names that overrides the ordering defined on the model through
   the `~odoo.models.BaseModel._order` attribute.

   To inverse the sorting order of a field, postfix it with `desc`, separated by a space.

> **Example:** 

```xml
<list default_order="sequence,name desc">
    ...
</list>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`decoration-<style>`**

   :noindex:

   The style that should be applied to matching records' rows, as a Python expression that evaluates
   to a bool.

   `<style>` must be replaced by one of `bf` (bold), `it` (italic), `info`, `warning`, `danger`,
   `muted`, `primary`, and `success`.

> **Example:** 

```xml
<list decoration-danger="field_qty &gt; field_limit">
    ...
</list>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`

**`limit`**

   :noindex:

   The default size of a page. It must be strictly positive.

   :requirement: Optional
   :type: int
   :default: `80` for list views, `40` for X2many lists in form views

**`groups_limit`**

   :noindex:

   The default number of groups on a page when the list view is grouped. It must be strictly
   positive.

   :requirement: Optional
   :type: int
   :default: `80` for list views, `40` for X2many lists in form views

**`expand`**

   :noindex:

   Whether the first level of groups should be opened by default when the list view is grouped.

> **Warning:** It may be slow, depending on the number of groups.

   :requirement: Optional
   :type: bool
   :default: `False`

**`sample`**

   :noindex:

   Whether the view should be populated with a set of sample records if none are found for the
   current model.

   These fake records have heuristics for certain field names/models. For example, a field
   `display_name` on the model `res.users` will be populated with sample people names, while an
   `email` field will be in the form `firstname.lastname@sample.demo`.

   The user is unable to interact with these data, and they will be discarded as soon as an action
   is performed (record created, column added, etc.).

   :requirement: Optional
   :type: bool
   :default: `False`


## Components


List views accept the following children elements: [field](reference/view_architectures/list/field), [button](reference/view_architectures/list/button), [groupby](reference/view_architectures/list/groupby), [header](reference/view_architectures/list/header), [control, and create](reference/view_architectures/list/control).

Placeholders are denoted in all caps.


### `field`: display field values


The `field` element renders (and allows editing of, possibly) a single field of all current records
as a column.

Using the same field multiple times in a list view is not supported

```xml
<list>
    <field name="FIELD_NAME"/>
</list>
```

The `field` element can have the following attributes:

**`name`**

   :noindex:

   The name of the field to render.

   :requirement: Mandatory
   :type: str

**`widget`**

   :noindex:

   The widget used to represent the field. The selected widget can change the way the field is
   rendered and/or the way it can be edited. It refers to a Javascript implementation (an Owl
   component) registered to the `fields` registry.

   :requirement: Optional
   :type: str


**`string`**

   :noindex:

   The label of the field.

   :requirement: Optional
   :type: str
   :default: The `string` attribute of the model's field


**`optional`**

   :noindex:

   Make the visibility of the field optional. The field's column can be hidden or shown through a
   button on the view's header.

   It can have two different values:

**`show`**

      :noindex:

      The field is shown by default.

**`hide`**

      :noindex:

      The field is hidden by default.

> **Example:** 

```xml
<field name="fname_a" optional="show"/>
<field name="fname_b" optional="hide"/>
```

   :requirement: Optional
   :type: str

**`readonly`**

   :noindex:

   Whether the field can be modified by the user (`False`) or is read-only (`True`), as a Python
   expression that evaluates to a bool.

> **Example:** 

```xml
<field name="fname_a" readonly="True"/>
<field name="fname_b" readonly="name_a in [fname_b, parent.fname_d]"/>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`


**`required`**

   :noindex:

   Whether the field can be left empty (`False`) or must be set (`True`), as a Python expression
   that evaluates to a bool.

> **Example:** 

```xml
<field name="fname_a" required="True"/>
<field name="fname_b" required="fname_c != 3"/>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`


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


**`column_invisible`**

   :noindex:

   Whether the column is visible (`False`) or hidden (`True`), as a Python expression that evaluates
   to a bool.

   Unlike `invisible`, it affects the entire column, and is evaluated without the subtree values.

> **Example:** 

```xml
<field name="product_is_late" column_invisible="parent.has_late_products == False"/>
<button type="object" name="action_confirm" column_invisible="context.get('hide_confirm')"/>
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


**`decoration-<style>`**

   :noindex:

   The style that should be applied to matching records' field, as a Python expression that
   evaluates to a bool.

   `<style>` must be replaced by one of `bf` (bold), `it` (italic), `info`, `warning`, `danger`,
   `muted`, `primary`, and `success`.

> **Example:** 

```xml
<field name="name" decoration-bf="1"/>
<field name="quantity" decoration-info="state == 'draft'"/>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`

**`sum, avg`**

   :noindex:

   The aggregate to display at the bottom of the column. The aggregation is computed on only
   records that are currently displayed. The aggregation operation must match the corresponding
   field's `aggregator`.

> **Example:** 

```xml
<field name="sent" sum="Total" />
<field name="clicks_ratio" avg="Average"/>
```

   :requirement: Optional
   :type: str
   :default: `''`

**`width`**

   :noindex:

   The list view always tries to optimize the available space among columns. For some field types,
   this is done by enforcing a width, depending on the field type. For instance, we know exactly the
   number of pixels required to display a date, so we can ensure that a column for a date field
   doesn't take more space than what is strictly necessary, thus leaving the extra space for the
   other columns. However, the framework can't guess the adequate width for every field types. For
   instance, char fields can be used to encode large values, or 3-letter country codes. In the
   latter case, one can set the width directly in the arch (e.g. `width="40px"`). It represents
   the width (always in pixels) required to render the values inside the cells. The width of the
   column will then be the sum of the given value and the cells' left and right paddings.

   :requirement: Optional
   :type: str
   :default: `''`

**`nolabel`**

   :noindex:

   Whether the field's column header should remain empty. If set, the column will not be sortable.

   It accepts only the value `'1'`

   :requirement: Optional
   :type: str
   :default: `''`

> **Note:** When a list view is grouped, numeric fields are aggregated and displayed for each group. Also, if there are too many records in a group, a pager appears on the right of the group row. For this reason, it is a bad practice to have a numeric field in the last column when the list view is in a situation where it can be grouped. However, it does not pose a problem for X2many fields in a form view, as they cannot be grouped.

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list_field.svg :align: center * - .. code-block:: xml <list> <field name="name" string="My Custom Name"/> <field name="amount" sum="Total"/> <field name="currency_id"/> <field name="tax_id"/> </list>


### `button`: display action buttons


```xml
<list>
    <button type="object" name="ACTION" string="LABEL"/>
    <button type="object" name="ACTION" icon="FONT_AWESOME"/>
</list>
```

The `button` element can have the following attributes:

**`type`**

   :noindex:

   The type of the button indicating how it behaves. It can have two different values:

**`object`**

      :noindex:

      Call a method on the view's model. The button's `name` is the method that is called with the
      current record ID and the current `context`.

**`action`**

      :noindex:

      Load and execute an `ir.actions` action record. The button's `name` is the XMLID of the
      action to load. The `context` is extended with the view's model (as `active_model`) and with
      the current record (as `active_id`).

> **Example:** 

```xml
<button type="object" name="action_create_new" string="Create document"/>
<button type="action" name="addon.action_create_view" string="Create and Edit"/>
```

   :requirement: Mandatory if the `special` attribute is not set
   :type: str


**`name`**

   :noindex:

   The method to call if the `type` is `object`. The `XMLID` of the
   action to load if the `type` is `action`, either in raw format or in `%(XMLID)d` format.

   :requirement: Optional
   :type: str
   :default: `''`


**`string`**

   :noindex:

   The button's text if there is no `icon`, the `alt` text for the icon otherwise.

> **Example:** 

```xml
<button type="object" name="action_create_new" string="Create document"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`icon`**

   :noindex:

   The icon to use to display the button. See [icons](reference/user_interface/ui_icons) for
   the reference list.

> **Example:** 

```xml
<button type="object" name="remove" icon="fa-trash"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`help`**

   :noindex:

   The tooltip message shown when hovering with the mouse cursor.

> **Example:** 

```xml
<button type="object" name="remove" icon="fa-trash" help="Revoke"/>
```

   :requirement: Optional
   :type: str
   :default: `''`


**`context`**

   :noindex:

   The context that is merged into the view's context when performing the button's call, as a Python
   expression that evaluates to a dict.

> **Example:** 

```xml
<button name="button_confirm" type="object" context="{'BUSINESS_KEY': ANY}" string="LABEL"/>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `{}`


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


**`column_invisible`**

   :noindex:

   Whether the column is visible (`False`) or hidden (`True`), as a Python expression that evaluates
   to a bool.

   Unlike `invisible`, it affects the entire column, and is evaluated without the subtree values.

> **Example:** 

```xml
<field name="product_is_late" column_invisible="parent.has_late_products == False"/>
<button type="object" name="action_confirm" column_invisible="context.get('hide_confirm')"/>
```

   :requirement: Optional
   :type: [Python expression](reference/view_architectures/python_expression)
   :default: `False`


**`class`**

   :noindex:

   The `HTML class <https://en.wikipedia.org/wiki/HTML_attribute>`_ to set on the generated element.

   The styling uses the `Bootstrap <https://getbootstrap.com>`_ framework and [UI icons](reference/user_interface/ui_icons). Common Odoo classes include:

   - `oe_inline`: prevents the usual line break following fields, and limits their span;
   - `oe_left`, `oe_right`: `floats <https://developer.mozilla.org/en-US/docs/Web/CSS/float>`_ the
     element to the corresponding direction;
   - `oe_read_only`, `oe_edit_only`: only displays the element in the corresponding form mode;
   - `oe_avatar`: for image fields, displays images as an "avatar" (max 90x90 square);
   - `oe_stat_button`: defines a particular rendering to dynamically display information while being
     clickable to target an action.

> **Example:** 

```xml
<field name="fname" class="oe_inline oe_left oe_avatar"/>
```

> **Example:** 

```xml
<button type="object" name="ACTION" class="oe_stat_button" icon="FONT_AWESOME" help="HELP">
   <div class="o_field_widget o_stat_info">
      <span class="o_stat_value"><FIELD/></span>
      <span class="o_stat_text">TEXT</span>
   </div>
</button>
```

   :requirement: Optional
   :type: str
   :default: `''`


> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list_button.svg :align: center * - .. code-block:: xml <list> <field name="name"/> <button type="edit" name="edit" icon="fa-edit" title="Edit"/> <button type="object" name="my_method" string="Button1" column_invisible="context.get('hide_button')" invisible="amount &gt; 3"/> <field name="amount"/> <field name="currency_id"/> <field name="tax_id"/> </list>


### `groupby`: define group headers


The `groupby` element is used to define group headers with [button](reference/view_architectures/list/button) elements when grouping records on
`~odoo.fields.Many2one` fields. It also accepts [field](reference/view_architectures/list/field) elements, which can be used for modifiers. These fields
thus belong on the Many2one co-model. These extra fields are fetched in batch.

```xml
<list>
    ...
    <groupby name="FIELD_NAME">
        <BUTTONS/>
        <FIELDS/>
    </groupby>
</list>
```

The `groupby` element can have the following attributes:

**`name`**

   :noindex:

   The name of the a `~odoo.fields.Many2one` field to use as header.

   A special [button](reference/view_architectures/list/button) element with `type="edit"` can
   be defined to open the Many2one field's form view.

   :requirement: Mandatory
   :type: str

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list_groupby.svg :align: center * - .. code-block:: xml <list> <field name="name"/> <field name="amount"/> <field name="currency"/> <field name="tax_id"/> <groupby name="partner_id"> <button type="edit" name="edit" icon="fa-edit" title="Edit"/> <field name="email"/> <button type="object" name="my_method" string="Button1" invisible="email == 'jhon@conor.com'"/> </groupby> </list>

> **Note:** Fields inside the `groupby` element are used only to fetch and store the value, but they are never displayed.


### `header`: display workflow buttons


```xml
<list>
    <header>
        <BUTTONS/>
    </header>
    ...
</list>
```

The `header` element accepts the following children elements:

**`button`**

   :noindex:

   The `button` element allows defining buttons in the control panel. It is the same element as the
   [button element in list views](reference/view_architectures/list/button), but it accepts
   one more attribute when placed inside a `header` element:

**`display`**

      :noindex:

      Make the button available at all time, without having to select records.

      It accepts only the value `always`.

> **Example:** 

```xml
<header>
    <button name="toDoAlways" type="object" string="Always displayed" display="always"/>
    <button name="toDoSelection" type="object" string="Displayed if selection"/>
</header>
```

      :requirement: Optional
      :type: str
      :default: `''`

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list_header.svg :align: center * - .. code-block:: xml <list> <header> <button type="object" name="to_draft" string="Button1" invisible="context.get('hide_button')"/> </header> <field name="name"/> <field name="amount"/> <field name="currency"/> <field name="tax_id"/> </list>


### `control`: customize create and delete actions


The `control` element allows to customize the create and delete actions. In particular, it allows
to add special create buttons with specific contexts, to use regular view buttons as create
actions, and to make the create and delete actions available only under certain conditions.

> **Important:** The `control` element is only supported in list views inside `~odoo.fields.One2many` or `~odoo.fields.Many2many` fields.

```xml
<list>
   <control>
       <create string="LABEL"/>
       <BUTTONS/>
       <delete invisible="parent.is_sent">
    </control>
    ...
</list>
```

The `control` element takes no attributes. It accepts the following children elements:

**`create`**

   :noindex:

   The given `create` elements replace the default **Add a line** button.
   A `create` element can have the following attributes:

**`string`**

      :noindex:

      The button's text.

      :requirement: Mandatory
      :type: str

**`context`**

      :noindex:

      The context that is merged into the view's context when performing the button's call, as a Python
      expression that evaluates to a dict.

      :requirement: Optional
      :type: [Python expression](reference/view_architectures/python_expression)
      :default: `{}`

**`invisible`**

      :noindex:

      Whether the element is visible (`False`) or hidden (`True`), as a Python expression that evaluates to a
      bool. The parent record and the context can be used in the expresion.

      :requirement: Optional
      :type: [Python expression](reference/view_architectures/python_expression)
      :default: `False`

**`button`**

   :noindex:

   Like [regular view buttons](reference/view_architectures/list/button)

**`delete`**


   The `delete` element allows to conditionnaly hide the delete icon, row by row. There can only be
   one child of this type. It can have only one attribute:

**`invisible`**

      :noindex:

      Same as for `create`, except that in this case the record itself can also be used in the
      expresion.

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/list_control.svg :align: center * - .. code-block:: xml <list> <field name="name"/> <field name="amount"/> <field name="currency"/> <field name="tax_id"/> <control> <create string="Add an item"/> <create string="Add a section" context="{'default_type': 'section'}"/> <create string="Add a note" context="{'default_type': 'note'}"/> </control> </list>