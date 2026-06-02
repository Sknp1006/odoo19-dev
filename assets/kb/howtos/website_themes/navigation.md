<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Navigation


You can easily modify the navigation with the Website Builder to fit your needs.

In this chapter, you will learn how to:

- Delete and create menu items.
- Create a dropdown menu.
- Create a mega menu.


# Default


Odoo automatically generates some basic menu items depending on the apps you installed. For example,
the Website app adds two items to the main menu. These items are linked to pages, which are also
automatically created.

Delete default menu items.

```xml
<!-- Delete: Contact us and Shop menu items -->
<delete
   model="website.menu"
   search="[('url','in', ['/contactus', '/shop']), ('website_id', '=', 1)]" />
```


# Menu item


**Declaration**

```xml
<record id="menu_about_us" model="website.menu">
    <field name="name">About us</field>
    <field name="url">/about-us</field>
    <field name="parent_id" search="[
        ('url', '=', '#'),
        ('website_id', '=', 1)]" />
    <field name="website_id">1</field>
    <field name="sequence" type="int">10</field>
</record>
```


## New window


Open the link's URL in a new tab.

```xml
<record id="..." model="website.menu">
    <field name="new_window" eval="True" />
</record>
```


## External Links


Add a link to an external website.

```xml
<record id="..." model="website.menu">
    <field name="url">https://www.odoo.com</field>
</record>
```


## Anchor


Link to a specific section of a page.

```xml
<record id="..." model="website.menu">
    <field name="url">/about-us#our-team</field>
</record>
```


# Dropdown menu


**Declaration**

```xml
<record id="menu_services" model="website.menu">
    <field name="name">Services</field>
    <field name="website_id">1</field>
    <field name="parent_id" search="[
        ('url', '=', '#'),
        ('website_id', '=', 1)]" />
    <field name="sequence" type="int">...</field>
</record>
```

Add an item to a dropdown menu.

```xml
<record id="menu_services_item_1" model="website.menu">
    <field name="name">Item 1</field>
    <field name="url">/dropdown/item-1</field>
    <field name="website_id">1</field>
    <field name="parent_id" ref="website_airproof.menu_services" />
    <field name="sequence" type="int">...</field>
</record>
```


# Mega menu


A mega menu is a dropdown menu with additional possibilities and not just a list of links. In a
mega menu, you can use any kind of content (text, images, icons, ...).

In Odoo, you can select a mega-menu template in the list. If you don't need a custom layout, you
can re-use the template structure in the `mega_menu_content` field like any static content.

**Declaration**

```xml
<record id="menu_mega_menu" model="website.menu">
   <field name="name">Mega Menu</field>
   <field name="parent_id" search="[
      ('url', '=', '#'),
      ('website_id', '=', 1)]" />
   <field name="website_id">1</field>
   <field name="sequence" type="int">..</field>
   <field name="is_mega_menu" eval="True" />
   <field name="mega_menu_classes">...</field>
   <field name="mega_menu_content" type="html">
      <section class="s_mega_menu_multi_menus py-4 o_colored_level o_cc o_cc1">
            <div class="container">
               <div class="row">
                  <div class="col-12 col-sm py-2 text-center">
                        <h4 class="o_default_snippet_text">First Menu</h4>
                        <nav class="nav flex-column">
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                        </nav>
                  </div>
                  <div class="col-12 col-sm py-2 text-center">
                        <h4 class="o_default_snippet_text">Second Menu</h4>
                        <nav class="nav flex-column">
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                        </nav>
                  </div>
                  <div class="col-12 col-sm py-2 text-center">
                        <h4 class="o_default_snippet_text">Third Menu</h4>
                        <nav class="nav flex-column">
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                        </nav>
                  </div>
                  <div class="col-12 col-sm py-2 text-center">
                        <h4 class="o_default_snippet_text">Last Menu</h4>
                        <nav class="nav flex-column">
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 1</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 2</a>
                           <a href="#" class="nav-link o_default_snippet_text" data-name="Menu Item">Menu Item 3</a>
                        </nav>
                  </div>
               </div>
            </div>
      </section>
   </field>
</record>
```

Beside that, you might need to create something more visually advanced with a custom template.
Feel free to check how the `standard templates <{GITHUB_PATH}/addons/website/views/snippets/s_mega_menu_odoo_menu.xml>`_
are built in the Odoo source code.


## Custom template


Create your own template and add it to the list.

**Layout**

```xml
<template id="s_mega_menu_airproof" name="Airproof" groups="base.group_user">
   <section class="s_mega_menu_airproof o_cc o_cc1 pt40">
      <!-- Content -->
   </section>
</template>
```

**Option**

Use the following code to add an option for your new custom mega menu on the Website Builder.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<templates xml:space="preserve">
   <t t-name="website_airproof.MegaMenuOption" t-inherit="website.MegaMenuOption" t-inherit-mode="extension">
      <xpath expr="//BuilderSelect[@id=&quot;'mega_menu_template_opt'&quot;]" position="inside">
         <BuilderSelectItem
            title.translate="Airproof"
            actionParam="{
               view: `website_airproof.s_mega_menu_airproof`,
               templateClass: 's_mega_menu_airproof',
            }">
            <Img class="'w-75 mx-auto my-3'" src="'/website_airproof/static/src/img/wbuilder/template-header-opt.svg'" />
         </BuilderSelectItem>
      </xpath>
   </t>
</templates>
```