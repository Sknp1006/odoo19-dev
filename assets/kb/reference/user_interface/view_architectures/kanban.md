<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Kanban View

## Kanban

Kanban views are used as a `kanban board <https://en.wikipedia.org/wiki/Kanban_board>`_
visualisation: they display records as "cards", halfway between a [list](reference/view_architectures/list) and a [form](reference/view_architectures/form) view.

Records may be grouped in columns for use in workflow visualisation or manipulation (e.g., tasks or
work-progress management), or ungrouped (used simply to visualize records).

The root element of Kanban views is `kanban`.

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/kanban.svg :align: center * - .. code-block:: xml <kanban> ... </kanban>

> **Note:** Kanban views load and display a maximum of ten columns. Any column after that is closed but can still be opened by the user.


## Root attributes


Optional attributes can be added to the root element `kanban` to customize the view.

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


**`class`**

   :noindex:

   Add HTML classes to the root HTML element of the view.

   :requirement: Optional
   :type: str
   :default: `''`

**`examples`**

   :noindex:

   The key in the `KanbanExamplesRegistry` of the examples that can be browsed when creating a new
   column in the grouped kanban view.

> **See also:** `Use of the examples attribute in the utm module <{GITHUB_PATH}/addons/utm/static/src/js/utm_campaign_kanban_examples.js>`_

   :requirement: Optional
   :type: str
   :default: `''`

**`group_create`**

   :noindex:

   Whether the **Add a new column** bar is visible.

   :requirement: Optional
   :type: bool
   :default: `True`

**`group_delete`**

   :noindex:

   Whether columns can be deleted via the cog menu.

   :requirement: Optional
   :type: bool
   :default: `True`

**`group_edit`**

   :noindex:

   Whether columns can be edited via the cog menu.

   :requirement: Optional
   :type: bool
   :default: `True`

**`groups_draggable`**

   :noindex:

   Whether columns can be reordered.

   :requirement: Optional
   :type: bool
   :default: `True`

**`records_draggable`**

   :noindex:

   Whether records can be dragged when the kanban view is grouped.

   :requirement: Optional
   :type: bool
   :default: `True`

**`archivable`**

   :noindex:

   Whether records belonging to a column can be archived and unarchived when the `active` field is
   defined on the model.

   :requirement: Optional
   :type: bool
   :default: `True`

**`quick_create`**

   :noindex:

   Whether it should be possible to create records without switching to the form view.

   :requirement: Optional
   :type: bool
   :default: `True` when the kanban view is grouped by many2one, selection, char, or boolean fields,
             otherwise `False`

**`quick_create_view`**

   :noindex:

   The reference of the [form](reference/view_architectures/form) view to open when using the
   quick creation of records.

   :requirement: Optional
   :type: str
   :default: `''`

**`on_create`**

   :noindex:

   The custom action to call when clicking on **Create**.

   If set to `'quick_create'`, the quick creation of records is used instead. If the quick creation
   is disabled, the standard create action is called.

   :requirement: Optional
   :type: str
   :default: `''`

**`can_open`**

   :noindex:

   By default, clicking on a kanban card opens the corresponding record in a form view.
   This behavior can be disabled by setting the attribute `can_open` to `False`.

   :requirement: Optional
   :type: bool
   :default: `True`

**`highlight_color`**

   :noindex:

   Name of the integer field used to color the left border of the kanban cards.

   :requirement: Optional
   :type: str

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


Kanban views accept the following children elements: [templates](reference/view_architectures/kanban/templates), [field](reference/view_architectures/kanban/field), [header](reference/view_architectures/kanban/header), [progressbar](reference/view_architectures/kanban/progressbar).


### `templates`: define cards structure


The `templates` element is used to define the [QWeb templates](reference/qweb) that structure
the kanban cards.

The definition of a card's structure can be split into multiple templates for clarity, but at least
one root `card` template must be defined.

An additional template can be defined: `menu`. If defined, it is rendered inside a dropdown
that can be toggled with a vertical ellipsis (**⋮**) on the top right of the card.

The templates are written in [JavaScript QWeb](reference/qweb/javascript).

```xml
<kanban>
   <templates>
      <t t-name="card">
         <field name="name"/>
      </t>
   </templates>
</kanban>
```

> **Warning:** These are QWeb templates, not `Owl <https://github.com/odoo/owl>`_ templates, meaning that directives like `t-on-click` aren't available.

Fields
******

Inside those templates, the `field` element allows to render a field. It can have the following
attributes:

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


By default, field nodes are replaced by a `span` containing their formatted value, unless the
`widget` attribute is specified, in which case their rendering and behavior depends on the
corresponding widget. The `widget` attribute can have different values including:

**`handle`**

     :noindex:

     Allows reordering records with a drag and drop, using the corresponding field as order.

**`kanban_color_picker`**

     :noindex:

     Allows editing a color (integer) field. Combined with the root attribute `highlight_color`,
     allows editing the color of the cards.

See the [Field section](reference/js/widgets) to discover
various widgets and their options.

Rendering Context
*****************

Kanban templates being rendered with the [QWeb engine](reference/qweb/javascript), they have
a *rendering context*, a set of variables available in the templates, containing useful information
and tools. Here're the available variables:

**`record`**

   :noindex:

   An object with all the fields defined in the view. Each field has two attributes: `value`
   and `raw_value`. The former is formatted according to current user parameters, while the latter
   is the raw value (e.g. the `id` for a many2one field). This object is useful for instance, for
   using field values inside `t-if` conditions. For display purposes, we recommend using the
   `<field>` tag.

> **Example:** 

```xml
<kanban>
   <templates>
      <field name="is_company"/>
      <t t-name="card">
         <field name="name"/>
         <field t-if="!record.is_company.raw_value" name="parent_id">
      </t>
   </templates>
</kanban>
```

**`widget`**

   :noindex:

   An object with 2 keys defining the available actions for the user:

   - `editable`: true if the user can edit records, false otherwise;
   - `deletable`: true if the user can delete records, false otherwise.

   This is useful to conditionally display elements requiring specific access rights.

> **Example:** 

```xml
<kanban>
   <templates>
      <t t-name="card">
         <field name="name"/>
      </t>
      <t t-name="menu">
         <a t-if="widget.deletable" role="menuitem" type="delete" class="dropdown-item">Delete</a>
      </t>
   </templates>
</kanban>
```

**`context`**

   :noindex:

   The current context propagated from either the action that opens the kanban view, or the one2many
   or many2many field that embeds the kanban view in a form view.

**`read_only_mode`**

   :noindex:

   Indicates that the view is readonly.

   :type: bool

**`selection_mode`**

   :noindex:

   Whether the kanban view is opened when selecting a many2one or many2many field (in mobile
   environment).

   :type: bool

**`luxon`**

   :noindex:

   The `luxon <https://moment.github.io/luxon/api-docs/index.html>`_ object, allowing to
   manipulate date and datetime field values.

**`JSON`**

   :noindex:

   The Javascript `JSON <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON>`_
   namespace object containing a `parse` method allowing to parse json field values into Javascript
   Objects.

Buttons and links
*****************

While most of the kanban templates are standard [QWeb templates](reference/qweb), the kanban
view processes `button` and `a` elements is a special way. Buttons and links with a `type` attribute
perform different operations than their standard HTML function. The `type` attribute can have the
values `action` and `object` of [regular buttons](reference/view_architectures/list/button),
or the following values:

**`open`**

     :noindex:

     Clicking the element opens the card's record in form view.

**`delete`**

     :noindex:

     Clicking the element deletes the card's record and removes the card.

**`archive`**

     :noindex:

     Clicking the element archives the card's record and removes the card.

**`unarchive`**

     :noindex:

     Clicking the element unarchives the card's record and removes the card.

**`set_cover`**

     :noindex:

     Clicking the element allows to select an image to set as cover image of the record.

Widgets
*******

The `widget` element allows to insert dynamically generated (in Javascript) html inside the cards. It
has a mandatory `name` attribute, referring to a Javascript implementation (an Owl component)
registered to the `view_widgets` registry.

.. todo: document view_widgets registry and standard widgets

See the [Widget section](reference/javascript_reference/view_widgets) to discover various
widgets and their options.

Layouts
*******

Several card layouts can be easily obtained using standard html elements and `Bootstrap utility
classes <https://getbootstrap.com/docs/5.0/utilities/api/>`_. By default, the card is a `flexbox
container <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout/Basic_concepts_of_flexbox>`_
with `column` direction.

> **Example:** 

```xml
<kanban>
   <templates>
      <t t-name="card">
         <field class="fw-bold fs-5" name="display_name"/>
         <field class="text-muted" name="parent_id"/>
         <field name="tag_ids" widget="many2many_tags"/>
      </t>
   </templates>
</kanban>
```

The `footer` html element is styled to stick to the bottom of the card, and is as a flexbox
container with `row` direction, allowing to easily display several fields on the same line.

> **Example:** 

```xml
<kanban>
   <templates>
      <t t-name="card">
         <field class="fw-bold fs-5" name="display_name"/>
         <field class="text-muted" name="parent_id"/>
         <field name="tag_ids" widget="many2many_tags"/>
         <footer>
            <field name="priority" widget="priority"/> <!-- bottom left corner -->
            <field class="ms-auto" name="activity_ids" widget="kanban_activity"/> <!-- bottom right corner -->
         </footer>
      </t>
   </templates>
</kanban>
```

To display some content, like an image, on the side of the card, one can use `aside` and `main` html
elements, with the `flex-row` classname on the card. The `main` node is a flexbox container like the
card is when there's no `aside`.

> **Example:** 

```xml
<kanban>
   <templates>
      <t t-name="card" class="flex-row">
         <aside>
            <field name="avatar_128" widget="image" alt="Avatar"/>
         </aside>
         <main class="ms-2">
            <field class="fw-bold fs-5" name="display_name"/>
            <field class="text-muted" name="parent_id"/>
            <field name="tag_ids" widget="many2many_tags"/>
            <footer>
               <field name="priority" widget="priority"/>
               <field class="ms-auto" name="activity_ids" widget="kanban_activity"/>
            </footer>
         </main>
      </t>
   </templates>
</kanban>
```

> **Tip:** The classname `o_kanban_aside_full` set on the `aside` element removes the padding so that the image spreads to the borders of the card.


### `field`: declare more fields to fetch


The `field` element can also be used *outside* the kanban [templates](reference/view_architectures/kanban/templates). In that case, it allows to declare fields that are
not displayed in the card, but still need to be fetched, for instance because their value is used
in a `t-if` condition.

> **Example:** 

```xml
<kanban>
   <templates>
      <field name="is_company"/>
      <t t-name="card">
         <field name="name"/>
         <field t-if="!record.is_company.raw_value" name="parent_id">
      </t>
   </templates>
</kanban>
```


### `header`: display buttons in the control panel


The `header` element is used to insert custom buttons in the control panel.

```xml
<kanban>
   <header>
      ...
   </header>
   ...
</kanban>
```

The `header` element accepts only `button` children elements, similar to [list views' button](reference/view_architectures/list/button) elements.

The `button` element used as a child element of the `header` element can have the following
additional attributes:

**`display`**

   :noindex:

   The display mode of the button. It can have two different values:

**`display`**

      :noindex:

      The button is displayed only when some records are selected; their action applies to the
      selected records.


**`always`**

      :noindex:

      The button is displayed at all times, even if no records are selected.

> **Important:** Only the `always` display mode is available because it is not yet possible to select records in a kanban view.

> **Example:** 

```xml
<header>
    <button name="toDoAlways" type="object" string="Always displayed" display="always"/>
    <button name="toDoSelection" type="object" string="Displayed if selection"/>
</header>
```

   :requirement: Optional
   :type: str
   :default: `display`


### `progressbar`: show progress bars on top of columns


The `progressbar` element is used to define a progress bar to display on top of kanban columns in
grouped kanban views.

```xml
<kanban>
    <progressbar field="FIELD_NAME"/>
    ...
</kanban>
```

The `progressbar` element can have the following attributes:

**`field`**

   :noindex:

   The name of the field on which the progress bar's sub-groups
   are based.

   :requirement: Mandatory
   :type: str

**`colors`**

   :noindex:

   The mapping of the progress bar's field values to the color values `muted`, `success`, `warning`,
   and `danger`.

   :requirement: Mandatory
   :type: `JSON
          <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON>`_

**`sum_field`**

   :noindex:

   The name of the field to use in a sum displayed next to the progress bar. If not set, the total
   number of records is displayed instead.

   :requirement: Optional
   :type: str
   :default: `''`

> **Possible structure and representation of its rendering:** .. list-table:: :class: o-showcase-table * - .. image:: view_architectures/kanban_progressbar.svg :align: center * - .. code-block:: xml <kanban> <progressbar field="activity_state" colors="{'planned': 'success', 'today': 'warning', 'overdue': 'danger'}" sum_field="expected_revenue"/> <templates> ... </templates> </kanban>

### `control`: customize create and delete actions


Like for [list views](reference/view_architectures/list/control).

> **TODO:** 

  - kanban-specific CSS
  - kanban structures/widgets (vignette, details, ...)

.. ALL VIEWS BELOW HAVE NOT YET BEEN CONVERTED TO THE NEW REFERENCE DOCUMENTATION FORMAT