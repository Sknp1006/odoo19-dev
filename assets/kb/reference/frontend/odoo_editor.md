<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Odoo Editor


Odoo Editor is Odoo's own rich text editor. Its sources can be found in the
`odoo-editor directory
<{GITHUB_PATH}/addons/web_editor/static/src/js/editor/odoo-editor>`_.

# Powerbox


The Powerbox is a piece of user interface that contains
[commands](reference/frontend/odoo_editor/powerbox/command) organized
into [categories](reference/frontend/odoo_editor/powerbox/category). It
appears when typing `/` in the editor. The commands can be filtered when the
user inputs text, and navigated with the arrow keys.

> [Image: odoo_editor/powerbox.png]

## Modifying the Powerbox


Only one Powerbox should be instantiated at the time, and that job is done by
the editor itself. Its Powerbox instance can be found in its `powerbox` instance
variable.
To change the Powerbox's contents and options, change the options passed to the
editor before it gets instantiated.

> **Important:** Never instantiate the Powerbox yourself. Always use the current editor's own instance instead.

> **Example:** Say we want to add a new command `Document` to the Powerbox, just for the `mass_mailing` module. We want to add it to a new category called `Documentation` and we want it all the way at the top of the Powerbox. `mass_mailing` `extends <{GITHUB_PATH}/addons/mass_mailing/static/src/js/wysiwyg.js>`_ `web_editor`'s `Wysiwyg class <{GITHUB_PATH}/addons/web_editor/static/src/js/wysiwyg/wysiwyg.js>`_, which instantiates the editor in its `start` method. Before doing so, it calls its own `_getPowerboxOptions` method, which can conveniently be overridden to add our new commands. Since `mass_mailing` already overrides `_getPowerboxOptions`, let's just add our new command to it:

```javascript
```

      _getPowerboxOptions: function () {
          const options = this._super();
          // (existing code before the return statement)
          options.categories.push({
              name: _t('Documentation'),
              priority: 300,
          });
          options.commands.push({
              name: _t('Document'),
              category: _t('Documentation'),
              description: _t("Add this text to your mailing's documentation"),
              fontawesome: 'fa-book',
              priority: 1, // This is the only command in its category anyway.
          });
          return options;
      }

> **Important:** 

      In order to allow the names and descriptions of your commands and
      categories to be translated, make sure to wrap them in the `_t` function.

> **Tip:** 

      To avoid out-of-control escalations, don't use random numbers for your
      priorities: look at which other priorities already exist and choose your
      value accordingly (like you would do for a `z-index`).

## Opening a custom Powerbox


It is possible to open the Powerbox with a custom set of categories and
commands, bypassing all pre-existing ones. To do that, call the `open` method of
the Powerbox and pass it your custom commands and categories.

> [Image: odoo_editor/powerbox-custom.png]

> **Example:** We need the current instance of the Powerbox, which can be found in the current editor. In the `Wysiwyg class <{GITHUB_PATH}/addons/web_editor/static/src/js/wysiwyg/wysiwyg.js>`_, you will find it as `this.odooEditor.powerbox`. Now to open it with our custom "Document" command in a custom "Documentation" category:

```javascript
```

      this.odooEditor.powerbox.open(
          [{
              name: _t('Document'),
              category: _t('Documentation'),
              description: _t("Add this text to your mailing's documentation"),
              fontawesome: 'fa-book',
              priority: 1, // This is the only command in its category anyway.
          }],
          [{
              name: _t('Documentation'),
              priority: 300,
          }]
      );

## Filtering commands


There are three ways to filter commands:

#. Via the `powerboxFilters`
   [Powerbox option](reference/frontend/odoo_editor/powerbox/options).
#. Via a given
   [command](reference/frontend/odoo_editor/powerbox/command)'s
   `isDisabled` entry.
#. The user can filter commands by simply typing text after opening the
   Powerbox. It will fuzzy-match that text with the names of the categories and
   commands.

> [Image: odoo_editor/powerbox-filtered.png]

## Reference


### Category


> **Note:** If several categories exist with the same name, they will be grouped into one. Its priority will be that defined in the version of the category that was declared last.


### Command


> **Note:** If the command points to a category that doesn't exist yet, that category will be created and appended at the end of the Powerbox.


### Options


The following options can be passed to OdooEditor, that will then be passed to
the instance of the Powerbox: