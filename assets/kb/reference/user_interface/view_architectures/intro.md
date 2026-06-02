<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# View Architectures

# View architectures

# Generic architecture


The architecture of a view is defined by XML data interpreted by the JavaScript framework.

For most views, there is a `\*.rng` file defining the attributes and possible architectures.
Some views are not ruled by such a file either because they accept HTML content, or for performance
reasons.

> **Note:** The current context and user access rights may impact the view abilities.

> **See also:** [view_records](view_records)

# Python expression


When evaluating node attributes, e.g. the `readonly` modifier, it is possible to provide a **Python
expression** that will be executed in an environment that has access to the following variables:

- The names of all fields present in the current view, containing the value of the current record,
  except for `column_invisible` in [list view](reference/view_architectures/list/field);
  relational fields are given as a list of IDs;
- The ID of the current record;
- `parent`: the record that refers to the container; only inside sub-views of [relational
  fields](studio/fields/relational-fields);
- `context (dict)`: the current view's context;
- `uid (int)`: the id of the current user;
- `today (str)`: the current local date in the `YYYY-MM-DD` format;
- `now (str)`: the current local datetime in the `YYYY-MM-DD hh:mm:ss` format.

> **Example:** 

```xml
<field name="field_a" readonly="True"/>
<field name="field_b" invisible="context.get('show_me') and field_a == 4"/>
```

> **Example:** 

```xml
<field name="field_a"/>
<field name="x2m">
    <!-- sub-view -->
    <form>
        <field name="field_b" invisible="parent.field_a"/>
    </form>
</field>
```

# Settings


Settings views are a customization of the [form](reference/view_architectures/form) view. They
are used to display settings in a centralized place. They differ from generic form views in that
they have a search bar and a sidebar.

> **Example:** 

```xml
<app string="CRM" name="crm">
    <setting type="header" string="Foo">
        <field name="foo" title="Foo?."/>
        <button name="nameAction" type="object" string="Button"/>
    </setting>
    <block title="Title of group Bar">
        <setting help="this is bar" documentation="/applications/technical/web/settings/this_is_a_test.html">
            <field name="bar"/>
        </setting>
        <setting string="This is Big BAR" company_specific="1">
            <field name="bar"/>
        </setting>
    </block>
    <block title="Title of group Foo">
        <setting string="Personalize setting" help="this is full personalize setting">
            <div>This is a different setting</div>
        </setting>
    </block>
</app>
```


## Components


Settings views accept the [field](reference/view_architectures/form/field), [label](reference/view_architectures/form/label) and [button](reference/view_architectures/form/button) elements of [form](reference/view_architectures/form) views, as well as three additional children elements:
[app](reference/view_architectures/settings/app), [block](reference/view_architectures/settings/block), and [setting](reference/view_architectures/settings/setting).

Placeholders are denoted in all caps.


### `app`: declare the application


The `app` element is used to declare the application on the settings view. It creates an entry with
the logo of the application on the sidebar of the view. It also acts as delimiter when searching.

```xml
<form>
    <app string="NAME" name="TECHNICAL_NAME">
    ...
    </app>
</form>
```

The `app` element can have the following attributes:

**`string`**

   :noindex:

   The name of the application.

   :requirement: Mandatory
   :type: str

**`name`**

   :noindex:

   The technical name of the application (the name of the module).

   :requirement: Mandatory
   :type: str

**`logo`**

   :noindex:

   The `relative path`_ to the logo.

   :requirement: Optional
   :type: path_
   :default: A path computed with the `name` attribute: `/{name}/static/description/icon.png`

.. todo: document attribute notApp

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


### `block`: declare a group of settings


The `block` element is used to declare a group of settings. This group can have a title and a
description.

```xml
<form>
    <app string="NAME" name="TECHNICAL_NAME">
        ...
        <block title="TITLE">
            ...
        </block>
        ...
    </app>
```

  </form>

The `block` element can have the following attributes:

**`title`**

   :noindex:

   The title of the block of settings. One can search on its value.

   :requirement: Optional
   :type: str
   :default: `''`

**`help`**

   :noindex:

   The description of the block of settings. One can search on its value.

   :requirement: Optional
   :type: str
   :default: `''`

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


### `setting`: declare the setting


The `setting` element is used to declare the setting itself.

The first [field](reference/view_architectures/form/field) element in the setting is used as
the main field. It is placed on the left panel if it is a boolean field, and on the top of the right
panel otherwise. The field is also used to create the setting label if a `string` attribute is not
defined.

The `setting` element can also contain additional elements (e.g., HTML). All of those elements are
rendered in the right panel.

```xml
<form>
    <app string="NAME" name="TECHNICAL_NAME">
        <block title="TITLE">
            ...
            <setting string="SETTING_NAME">
                ...
                <field name="FIELD_NAME"/>
                ...
            </setting>
            ...
        </block>
    </app>
</form>
```

The `<setting>` element can have the following attributes:

**`type`**

   :noindex:

   By default, a setting is visually separated on two panels (left and right), and is used to edit a
   given [field](reference/view_architectures/form/field). By defining `type="header"`, a
   special kind of setting is rendered instead. This setting is used to modify the scope of the
   other settings. For example, on the Website application, this setting is used to indicate to
   which website the other settings apply. The header setting is visually represented as a banner on
   top of the screen.

   :requirement: Optional
   :type: str
   :default: `''`

**`string`**

   :noindex:

   The text used as the label of the setting.

   :requirement: Optional
   :type: str
   :default: The first field's label

**`title`**

   :noindex:

   The text used as a tooltip.

   :requirement: Optional
   :type: str
   :default: `''`

**`help`**

   :noindex:

   The description of the setting. This text is displayed just below the setting label (with the
   class `text-muted`).

   :requirement: Optional
   :type: str
   :default: `''`

**`company_dependent`**

   :noindex:

   Whether the setting is company-specific. If set, an icon is displayed next to the setting label.

   It accepts only the value `'1'`.

   :requirement: Optional
   :type: str
   :default: `''`

**`documentation`**

   :noindex:

   The `path`_ to the documentation on the setting. If set, a clickable icon is displayed next to
   the setting label. The path can be both an absolute or a `relative path`_. In the latter case, it
   is relative to `https://www.odoo.com/documentation/<version>`.

   :requirement: Optional
   :type: `path_`
   :default: `''`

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