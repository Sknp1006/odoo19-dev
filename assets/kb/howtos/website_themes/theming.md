<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Theming


After your development environment is fully set up, you can start building the skeleton of your
theme module. In this chapter, you will discover how to:

- Enable/disable the Website Builder's standard options and templates.
- Define the colors and fonts to use for your design.
- Get the most out of Bootstrap variables.
- Add custom styles and JavaScript.


# Theme module


Odoo comes with a default theme that provides minimal structure and layout. When you create a new
theme, you are extending the default theme.

Remember to add the directory containing your module to the `addons-path` command-line argument
when running Odoo in your development environment.


## Technical naming


The first step is to create a new directory.

```xml
website_airproof
```

> **Note:** Prefix it with `website_` and use only lowercase ASCII alphanumeric characters and underscores. In this documentation, we will use **Airproof** (a fictional project) as an example.


## File structure


Themes are packaged like any Odoo module. Even if you are designing a basic website, you need to
package its theme like a module.


```
website_airproof
├── data
├── i18n
├── static
│   ├── description
│   ├── fonts
│   ├── lib
│   ├── image_shapes // Shapes for images
│   ├── shapes // Shapes for background
│   └── src
│       ├── img
│       │   ├── content // For those used in the pages of your website
│       │   └── wbuilder // For those used in the builder
│       ├── js
│       ├── scss // Theme specific styles
│       ├── snippets // Custom snippets
│       └── website_builder // Options for the Website Builder
├── views
├── __init__.py
└── __manifest__.py
```


## Initialization


An Odoo module is also a Python package with a `__init__.py` file containing import
instructions for various Python files in the module. This file can remain empty for now.


## Declaration


An Odoo module is declared by its manifest file. This file declares a Python package as an Odoo
module and specifies the module's metadata. It must at least contain the `name` field, which is
always required. It usually contains much more information.

```python
{
   'name': 'Airproof Theme',
   'description': '...',
   'category': 'Website/Theme',
   'version': '{BRANCH}.0',
   'author': '...',
   'license': '...',
   'depends': ['website'],
   'data': [
      # ...
   ],
   'assets': {
      # ...
   },
}
```

> **Note:** - The file structure above is just a suggestion.  We could add as many other folders as needed in the project, such as `/controllers` to include controllers or `/views/backend` for backend views, etc. - To create a website theme, you only need to install the Website app. If you need other apps (Blogs, Events, eCommerce, ...), you can also add them. - Odoo version and major number are mandatory. However, patch number is optional. If you want to specify the required version of Odoo to run your module, you should use a five arguments structure, using the first two arguments to indicate your current Odoo version (`* = {BRANCH}`). .. image:: theming/versioning.png :alt: Module versioning :width: 300 Example: `{BRANCH}.1.0.0` `odoo_major.odoo_minor.module_major.module_minor.module_patch`

> **Warning:** Automated file inclusion using wildcard notations `(ex.: /myfolder/*.scss)` doesn't work in Odoo SaaS databases. In this case, include each file manually in the manifest.


# Default options


First, try to construct your theme by using Odoo's default options. This ensures two things:

#. You do not re-invent something which already exists. For example, as Odoo provides an option to
   add a border on the footer, you shouldn't recode it yourself. Instead, enable the default option
   first, then extend it if needed.
#. The user can still use all of Odoo's features with your theme. For example, if you recode the
   border on the footer, you may break the default option or make it useless, giving the user a bad
   experience. Also, your recode might not work as well as the default option, as other Odoo
   features may rely on it.

> **Tip:** - Use four spaces per indentation level. - Do not use tabs. - Never mix spaces and tabs.

> **See also:** [Odoo coding guidelines](../../../contributing/development/coding_guidelines)


## Odoo variables


Odoo declares many CSS rules, most entirely customizable by overriding the related SCSS variables.
To do so, create a `primary_variables.scss` file and add it to the `_assets_primary_variables`
bundle.

**Declaration**

```python
'assets': {
   'web._assets_primary_variables': [
      'website_airproof/static/src/scss/primary_variables.scss',
   ],
},
```

By reading the source code, variables related to options are easily noticeable.

```xml
:emphasize-lines: 9

<BuilderSelectItem
   id="'...'"
   title.translate="..."
   actionParam="[
      {
         action: 'websiteConfig',
         actionParam: {
             views: [...],
             vars: { 'header-template': 'sidebar' },
             checkVars: false,
         }
      }
   ]">
   <Img src="'/website_airproof/static/src/img/wbuilder/template-header-opt.svg'" class="'mw-100'" />
</BuilderSelectItem>
```

These variables can be overridden through the `$o-website-value-palettes` map, for example.


### Global


**Declaration**

```scss
$o-website-values-palettes: (
   (
      // Templates
      // Colors
      // Fonts
      // Buttons
      // ...
   ),
);
```

> **Tip:** That file must only contain definitions and overrides of SCSS variables and mixins.

> **See also:** `Primary variables SCSS <https://github.com/odoo/odoo/blob/62cad846a5c8adf52fc0450bc3f5cfd0492d0622/addons/website/static/src/scss/primary_variables.scss#L2096>`_


### Fonts


You can embed any font on your website. The Website Builder automatically makes them available in
the font selector.

**Declaration**

```scss
$o-theme-font-configs: (
   <font-name>: (
      'family': <CSS font family list>,
      'url' (optional): <related part of Google fonts URL>,
      'properties' (optional): (
         <font-alias>: (
            <website-value-key>: <value>,
            ...,
         ),
      ...,
   )
)
```

**Use**

```scss
$o-website-values-palettes: (
   (
      'font':                             '<font-name>',
      'headings-font':                    '<font-name>',
      'navbar-font':                      '<font-name>',
      'buttons-font':                     '<font-name>',
   ),
);
```


Google fonts
************

```scss
$o-theme-font-configs: (
   'Poppins': (
      'family':                         ('Poppins', sans-serif),
      'url':                            'Poppins:400,500',
      'properties' : (
         'base': (
            'font-size-base':           1rem,
         ),
      ),
   ),
);
```


Custom fonts
************

First, create a specific SCSS file to declare your custom font(s).

```python
'assets': {
   'web.assets_frontend': [
      'website_airproof/static/src/scss/fonts.scss',
   ],
},
```

Then, use the `@font-face` rule to allow you custom font(s) to be loaded on your website.

```scss
@font-face {
   font-family: "My Custom Font", Helvetica, Helvetica Neue, Arial, sans-serif;
   font-weight: 400;
   font-style: normal;
   src: url('/fonts/my-custom-font.woff') format('woff'),
        url('/fonts/my-custom-font.woff2') format('woff2');
}
```

```scss
$o-theme-font-configs: (
   'Proxima Nova': (
      'family':                         ('Proxima Nova', sans-serif),
      'properties' : (
         'base': (
            'font-size-base':           1rem,
         ),
      ),
   ),
);
```

> **Tip:** It is recommended to use the `.woff` and/or `.woff2` format for your fonts.


### Colors


The Website Builder relies on palettes composed of five named colors. Defining those in your theme
ensures it stays consistent.

> [Image: theming/theme-colors.png]

**Declaration**

```scss
$o-color-palettes: map-merge($o-color-palettes,
   (
      'airproof': (
         'o-color-1':                    #bedb39,
         'o-color-2':                    #2c3e50,
         'o-color-3':                    #f2f2f2,
         'o-color-4':                    #ffffff,
         'o-color-5':                    #000000,
      ),
   )
);
```

Add the created palette to the list of palettes offered by the Website Builder.

```scss
$o-selected-color-palettes-names: append($o-selected-color-palettes-names, 'airproof');
```

**Use**

```scss
$o-website-values-palettes: (
   (
      'color-palettes-name':              'airproof',
   ),
);
```

> [Image: theming/theme-colors-airproof.png]

**Color combinations**

Based on the previously defined five color palettes, the Website Builder automatically generates
five color combinations, each defining a color for the background, text, headings, links, primary
buttons, and secondary buttons. These colors can be customized later by the user.

> [Image: theming/theme-colors-big.png]

The colors used in a color combination are accessible and can be overridden through
`$o-color-palettes` using a specific prefix (`o-cc` for `color combination`).

```scss
$o-color-palettes: map-merge($o-color-palettes,
   (
      'airproof': (

         'o-cc*-bg':                     'o-color-*',
         'o-cc*-text':                   'o-color-*',
         'o-cc*-headings':               'o-color-*',
         'o-cc*-h2':                     'o-color-*',
         'o-cc*-h3':                     'o-color-*',
         'o-cc*-h4':                     'o-color-*',
         'o-cc*-h5':                     'o-color-*',
         'o-cc*-h6':                     'o-color-*',
         'o-cc*-link':                   'o-color-*',
         'o-cc*-btn-primary':            'o-color-*',
         'o-cc*-btn-primary-border':     'o-color-*',
         'o-cc*-btn-secondary':          'o-color-*',
         'o-cc*-btn-secondary-border':   'o-color-*',

      ),
   )
);
```

> **Note:** For each `o-cc*`, replace the `*` with the digit (1 - 5) corresponding to the desired color combination. The default text color is `o-color-5`. If the background is too dark, it will automatically change to the `o-color-4` color.

> **See also:** `Color combinations SCSS <https://github.com/odoo/odoo/blob/944d7c8d5d6bf97cba71644b615e081e4fff6595/addons/html_editor/static/src/scss/html_editor.common.scss#L16>`_

> **Demo page:** The Website Builder automatically generates a page to view the color combinations of the theme color palette: http://localhost:8069/website/demo/color-combinations


### Gradients


You can also define gradients for the menu, header, footer and copyright bar, directly in your
`primary_variables.scss` file.

**Declaration**

```scss
$o-website-values-palettes: (
   (
      'menu-gradient': linear-gradient(135deg, rgb(203, 94, 238) 0%, rgb(75, 225, 236) 100%),
      'header-boxed-gradient': [your-gradient],
      'footer-gradient': [your-gradient],
      'copyright-gradient': [your-gradient],
   ),
);
```


## Bootstrap variables


Odoo includes Bootstrap by default. You can use all variables and mixins of the framework.

If Odoo does not provide the variable you are looking for, there could be a Bootstrap variable that
allows it. Indeed all Odoo layouts respect Bootstrap structures and use Bootstrap components or
their extensions. If you customize a Bootstrap variable, you add a generic style for the whole user
website.

Use a dedicated file added to the `_assets_frontend_helpers` bundle to override Bootstrap
values and *not* the `primary_variables.scss` file.

**Declaration**

```python
'assets': {
   'web._assets_frontend_helpers': [
      ('prepend', 'website_airproof/static/src/scss/bootstrap_overridden.scss'),
   ],
},
```

**Use**

```scss
// Typography
$h1-font-size:                 4rem !default;

// Navbar
$navbar-nav-link-padding-x:    1rem!default;

// Buttons + Forms
$input-placeholder-color:      o-color('o-color-1') !default;

// Cards
$card-border-width:            0 !default;
```

> **Tip:** That file must only contain definitions and overrides of SCSS variables and mixins.

> **Warning:** Don't override Bootstrap variables that depend on Odoo variables. Otherwise, you might break the possibility for the user to customize them using the Website Builder. When an option is defined by a variable in `primary_variables.scss` and by a Boostrap variable, you should always go for an override through the primary variables. Do it via `bootstrap_overridden.scss` only if nothing exists in the primary variables.

> **See also:** `Bootstrap overridden SCSS <{GITHUB_PATH}/addons/web/static/lib/bootstrap/scss/_variables.scss>`_

> **Demo page:** http://localhost:8069/website/demo/bootstrap


### Font sizes


Odoo has CSS font size classes to separate style (font sizes) and semantic (tag and styles in
general). Both logic can be combined to be more flexible.

> **See also:** `Bootstrap documentation about display headings <https://getbootstrap.com/docs/5.3/content/typography/#display-headings>`_


Text style
**********

Odoo's Website Builder allows to select a style for your text. Some are just tag related like the
`Header` with no extra CSS class. Other combine tag and style directly applied on them like the
`Header 1 Display`.

> [Image: theming/font-styles.png]

```xml
<!-- h1 with display heading sizes -->
<h1 class="display-1">Heading 1 with Display Heading 1 size</h1>
<h1 class="display-2">Heading 1 with Display Heading 2 size</h1>
<h1 class="display-3">Heading 1 with Display Heading 3 size</h1>
<h1 class="display-4">Heading 1 with Display Heading 4 size</h1>

<!-- Lead text - named "Light" in the dropdown -->
<p class="lead">A text typically used as an introduction.</p>

<!-- Small text -->
<p class="o_small">Body text with a smaller size.</p>
```


Sizing classes
**************

The sizing classes are added on a freshly created `span` tag inside the targeted element (See
examples below).

> [Image: theming/sizing.png]


#### Heading and body text


Assuming these classes can be applied on any text element, take `h2` as an example below:

```xml
<!-- h2 sized like an h1 -->
<h2><span class="h1-fs">Heading</span></h2>

<!-- h2 sized with other heading sizes -->
<h2><span class="h2-fs">Heading</span></h2>
<h2><span class="h3-fs">Heading</span></h2>
<h2><span class="h4-fs">Heading</span></h2>
<h2><span class="h5-fs">Heading</span></h2>
<h2><span class="h6-fs">Heading</span></h2>

<!-- h2 sized like a normal paragraph (base size, 16px by default) -->
<h2><span class="base-fs">Heading</span></h2>

<!-- h2 sized like a small text (14px by default) -->
<h2><span class="o_small-fs">Heading</span></h2>
```


#### Display headings


If larger titles are needed, Odoo uses Bootstrap's Display Headings classes, from `display-1` to `6`.

```xml
<h2><span class="display-1-fs">Heading</span></h2>
<h2><span class="display-2-fs">Heading</span></h2>
<h2><span class="display-3-fs">Heading</span></h2>
<h2><span class="display-4-fs">Heading</span></h2>
```

> **Note:** The Website Builder allows the user to configure only sizes from `Display 1` to `Display 4`. You can set the other sizes (`5` and `6`) to use them in your code but the user won't be able to modify them directly within the Website Builder interface.


## Website settings


Global options related to the website can be set through the website record by following the
structure below.

**Declaration**

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo noupdate="1">
   <record id="website.default_website" model="website">
      <field name="name">Airproof</field>
      <field name="logo" type="base64" file="website_airproof/static/src/img/content/logo_airproof.png"/>
      <field name="favicon" type="base64" file="website_airproof/static/description/favicon.png" />
      <field name="shop_ppg">18</field>
      <field name="shop_ppr">3</field>
      <field name="shop_gap">16px</field>
      <field name="shop_opt_products_design_classes">
            o_wsale_products_opt_layout_catalog
            o_wsale_products_opt_design_cards
            o_wsale_products_opt_name_color_regular
            o_wsale_products_opt_thumb_cover
            o_wsale_products_opt_img_hover_zoom_out_light
            o_wsale_products_opt_has_cta
            o_wsale_products_opt_actions_onhover
            o_wsale_products_opt_wishlist_fixed
            o_wsale_products_opt_cc
            o_wsale_products_opt_cc1
            o_wsale_products_opt_rounded_2
            o_wsale_products_opt_actions_promote
            o_wsale_products_opt_actions_subtle
            o_wsale_products_opt_name_weight_bold
      </field>
      <field name="cookies_bar" eval="True" />
      <field name="contact_us_button_url">/contact-us</field>
      <field name="social_facebook">https://www.facebook.com/Airproof</field>
      <field name="social_instagram">https://www.instagram.com/airproof</field>
      <field name="social_linkedin">https://www.linkedin.com/company/airproof</field>
      <field name="social_youtube">https://www.youtube.com/c/airproof</field>
   </record>
</odoo>
```

> **See also:** `Website model <https://github.com/odoo/odoo/blob/51036f87a8753c9ecb9cd370342bd38e841c3d2c/addons/website_sale/models/website.py#L116>`_ from the eCommerce App: - Fields prefixed with `shop_` are related to the `/shop` page configuration; - Fields prefixed with `product_page_` are related to the product page configuration; - "[Cards Design](website_themes/building_blocks/custom/dynamic/products_options)" classes shared between `/shop` page and dynamic products snippet.

> **Note:** `website.default_website` is the default reference whenever you work with only one website. If there are several websites in your database, this record will refer to the default site (the first one).


## Views


For some options, in addition to the Website Builder variable, you also have to activate a specific
view.

By reading the source code, templates related to options are easily found.

```xml
<BuilderContext action="'websiteConfig'">
   <BuilderRow label.translate="...">
      <BuilderCheckbox actionParam="{views: ['website.show_website_info']}" />
   </BuilderRow>
</BuilderContext>
```

```xml
<template id="..." inherit_id="..." name="..." active="True"/>
<template id="..." inherit_id="..." name="..." active="False"/>
```

> **See also:** In such cases, the `<template id="...">` syntax should be preferred over the `<record id="..." model="ir.ui.view">` syntax when defining the record in XML. See [reference/data/template](reference/data/template), especially about the `active` value.


### Presets


In order to activate and deactivate views as presets, you should include those inside the
`presets.xml` file.

**Use**

```xml
<record id="module.view" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>
```

> **Example:** **Changing the menu items' horizontal alignment**

```xml
<record id="website.template_header_default_align_center" model="ir.ui.view">
   <field name="active" eval="True"/>
</record>
```

   The same logic can be used for others Odoo apps as well.

   **eCommerce - Display products categories**

```xml
 <record id="website_sale.products_categories" model="ir.ui.view">
    <field name="active" eval="False"/>
 </record>
```

   **Portal - Disable the language selector**

```xml
<record id="portal.footer_language_selector" model="ir.ui.view">
   <field name="active" eval="False"/>
</record>
```


# Assets


For this part, we will refer to the `assets_frontend` bundle located in the web module. This bundle
specifies the list of assets loaded on the website frontend (public pages), and the goal is to add
your SCSS and JS files to the bundle. The Website Builder uses its own bundles (for example:
`website.website_builder_assets` and `website.assets_wysiwyg`).

This is a non-exhaustive list of the frequently used bundles for a website:


## Styles


The Website Builder together with Bootstrap are great for defining the basic styles of your website.
But to design something unique, you should go a step further. For this, you can easily add any SCSS
file to your theme.

**Declaration**

```python
'assets': {
   'web.assets_frontend': [
      'website_airproof/static/src/scss/theme.scss',
   ],
},
```

Feel free to reuse the variables from your Bootstrap file and the ones used by Odoo in your
`theme.scss` file.

> **Example:** 

```javascript
 blockquote {
   border-radius: $rounded-pill;
   color: o-color('o-color-3');
   font-family: o-website-value('headings-font');
 }
```


## Interactivity


Odoo supports three different kinds of JavaScript files:

- [plain JavaScript files](frontend/modules/plain_js) (no module system),
- [native JavaScript module](frontend/modules/native_js), and
- [Odoo modules](frontend/modules/odoo_module) (using a custom module system).

Most new Odoo JavaScript codes should use the native JavaScript module system. It's simpler and
brings the benefit of a better developer experience with better integration with the IDE.

**Declaration**

```python
'assets': {
   'web.assets_frontend': [
      'website_airproof/static/src/js/theme.js',
   ],
},
```

> **Note:** If you want to include files from an external library, you can add them to the `/lib` folder of your module.

> **Tip:** - Use a linter (`ESLint <{GITHUB_PATH}/addons/web/tooling/_eslintrc.json>`_, ...). - Always add minified JavaScript libraries - Use `js_` prefixed CSS classes on elements you target with JavaScript. - Variables and functions should be *camelCased* (`myVariable`) instead of *snake_cased* (`my_variable`). - JavaScript classes use *PascalCase* (`MyClass`). - Do not name a variable `event`; use `ev` instead. This is to avoid bugs on non-Chrome browsers, as Chrome is magically assigning a global `event` variable (so if you use the `event` variable without declaring it, it will work fine on Chrome but crash on every other browser). - Use strict comparisons (`===` instead of `==`). - Use double quotes for all strings (such as `"Hello"`, `".x_nav_item"`). - If you're using native standard JS functions (`start()`, `willStart()`, `cleanForSave()`, etc), make sure you call the parent implementation (for example, `super.start(...arguments)`; check if it's necessary in the standard code).

> **See also:** - `Odoo JavaScript coding guidelines <https://github.com/odoo/odoo/wiki/Javascript-coding-guidelines>`_ - [Overview of the Odoo JavaScript framework](../../reference/frontend/javascript_reference) - `Odoo Experience Talk: Best practices to use the Website Builder like a professional designer <https://www.youtube.com/watch?v=-YPy5GqmUbc&ab_channel=Odoo>`_