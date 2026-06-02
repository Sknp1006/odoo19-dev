<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# UI icons


Odoo's user interface mostly relies on `FontAwesome4 icons <https://fontawesome.com/v4/icons/>`_.

To cover FontAwesome's lack of iconography for specific functionalities, we designed our own
icons: [Odoo UI icons](ui/odoo-ui-icons) and [Odoo Spreadsheet icons](ui/odoo-spreadsheet-icons).


# Odoo UI icons


The Odoo UI icons can be rendered using the main `oi` class in conjunction with the specific icon
class.

> **Example:** 

```html
<i class="oi oi-odoo"/>
```

## RTL adaptations


Directional icons have RTL adaptations which flip the icons by 180 degrees
when an RTL language is selected.


# Odoo Spreadsheet icons


The `Odoo Spreadsheet <{GITHUB_PATH}/addons/spreadsheet/static/src/o_spreadsheet>`_ icons are
defined as `<svg>` elements and rendered using QWeb `templates
<{OWL_PATH}/doc/reference/templates.md>`_.

> **Example:** 

```html
<t t-name="o-spreadsheet-Icon.GLOBAL_FILTERS">
    <svg width="20" height="20" viewbox="0 0 20 20">
        <path fill="currentColor" d="M1 3h12L7 9M5.5 6h3v11l-3-3M14 4h4v2h-4m-3 3h7v2h-7m0 3h7v2h-7"/>
    </svg>
</t>
```