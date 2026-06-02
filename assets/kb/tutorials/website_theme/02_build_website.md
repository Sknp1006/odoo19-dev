<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Chapter 2 - Build your website


# Create a page


Now that the theme has been set up, let's move on to creating the content.

First of all, start by creating your first theme page: the home page. For now, only indicate “Hello”
as content in the page.

> **Tip:** You will need to deactivate the default homepage.

> **See also:** See reference documentation on how to [desactivate a default page](website_themes/pages/default) and how to [start a new page](website_themes/pages/theme_pages).

<details><summary>Solutions</summary>


</details>

```python
'data': [
   # Pages
   'data/pages/home.xml',
]
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo noupdate="1">
   <!-- Deactivate default homepage -->
   <record id="website.homepage" model="ir.ui.view">
      <field name="active" eval="False"/>
   </record>
   <!-- Home -->
   <record id="page_home" model="website.page">
      <field name="name">Home</field>
      <field name="is_published" eval="True"/>
      <field name="is_homepage" eval="True" />
      <field name="key">website_airproof.page_home</field>
      <field name="url">/</field>
      <field name="type">qweb</field>
      <field name="website_id" eval="1"/>
      <field name="arch" type="xml">
         <t t-name="website_airproof.page_home">
            <t t-call="website.layout">
               <!-- Title -->
               <t t-set="additional_title">One step beyond the horizon | Airproof</t>
               <!-- Content -->
               <div id="wrap" class="oe_structure">
                  <p>Hello</p>
               </div>
            </t>
         </t>
      </field>
   </record>
</odoo>
```


# Add a media


If you want the client to be able to reuse certain pictures that you are going to add on the
website, they must be added to the image library.

To do the test, declare the drone image to add it to the library. You will find the `drone picture
here <{GITHUB_TUTO_PATH}/website_airproof/static/src/img/content/drone-robin.png>`_.

> **See also:** See reference documentation on how to [add a media](website_themes/media/images).

Go to the **Website Builder**, double-click on the **logo**, and you will see the
drone image in the library.

<details><summary>Solutions</summary>

To complete this exercise, you need to: #. Put your PNG in the right image folder. #. Create your `images.xml` file. You can find all the necessary information in the `images.xml <{GITHUB_TUTO_PATH}/website_airproof/data/images.xml>`_ file from our example module. #. Declare your file in the `__manifest__.py`.

</details>


# Add building blocks


Now, let's get into the real work. Start adding content to the pages.

In an Odoo website, we create the content of a page using building blocks. These can be compared to
snippets editable by the user in the Website Builder. The standard main container for any snippet
is a `section`.

Based on the Airproof design, add the following elements to the homepage :

- Create a section with the 3 boxes using the **Big boxes** building block.

  - For this section, you don't want the future user to be able to edit it via the Website Builder.
  - Put an opacity filter on the background image of the 3 boxes.

- Create another section containing a title and icons using the grid system.

You can use these `images <{GITHUB_TUTO_PATH}/website_airproof/static/src/img/content>`_ and `icons
<{GITHUB_TUTO_PATH}/website_airproof/static/src/img/content/icons>`_.

> **See also:** See reference documentation on how to [write standard building blocks](website_themes/building_blocks/layout) and how to use the [grid layout](website_themes/building_blocks/layout/grid).

> [Image: 02_build_website/building-block-column.png]

> [Image: 02_build_website/building-block-grid.png]

> **Tip:** To determine the code needed to create your building blocks : - | Create a test page via the website builder. | Drag & drop the building block that interests you and apply the right design. | Use the code generated via **Editor HTML/SCSS** in the menu. - You can also find the original building block code in Odoo : `odoo/addons/website/views/snippets/**.xml`.

<details><summary>Solutions</summary>

Find the solution in our Airproof example on `home.xml <{GITHUB_TUTO_PATH}/website_airproof/data/pages/home.xml>`_.

</details>


# Navigation


For now, the client is fine with the default header but has requested some navigation adjustments.

The client has requested the following changes:

- Add the `Airproof logo
  <{GITHUB_TUTO_PATH}/website_airproof/static/src/img/content/branding/airproof-logo.svg>`_. At the
  same time, set the name and favicon of the website.
- Remove the menu items to the homepage and the shop.
- Add a menu item to the future “About us” page.
- Replace the default blog item with a dropdown to display the different blogs: “Our latest news”
  and “Tutorials”.
- Add a mega-menu “Waterproof drones” to display the different products.

> **See also:** - See how to set up the [website settings](theming/module/website) (including the logo). - You can find the original mega-menu templates code in Odoo : `odoo/addons/website/views/snippets/s_mega_menu_**.xml <{GITHUB_PATH}/addons/website/views/snippets>`_ - See reference documentation on how to modifiy the [/developer/howtos/website_themes/navigation](/developer/howtos/website_themes/navigation).

> [Image: 02_build_website/mega-menu.png]

> **Tip:** - Make sure the Blog app is installed and create the two different blogs in the backend. - Create the different products via the backend. You can use the `product pictures <{GITHUB_TUTO_PATH}/website_airproof/static/src/img/content>`_ used in our example module.

> **Note:** - If you want to make the logo available in the Media dialog, you have to add the record image. - It could be interesting to put a [noupdate](website_themes/pages/theme_pages/noupdate) on the navigation so that the changes made later by your client won’t be overwritten if you have to update the module.

<details><summary>Solutions</summary>

To complete this exercise, you need to: #. Add the logo and favicon in the right folder. #. Put the website records in a `website.xml` file:

</details>

```xml
<record id="website.default_website" model="website">
   <field name="name">Airproof</field>
   <field name="logo" type="base64" file="website_airproof/static/src/img/content/branding/airproof-logo.svg"/>
   <field name="favicon" type="base64" file="website_airproof/static/description/airproof-favicon.png"/>
</record>
```

   #. Declare your `website.xml` file in `__manifest__.py`.
   #. Create your menu as in the `menu.xml <{GITHUB_TUTO_PATH}/website_airproof/data/menu.xml>`_
      from our Airproof example.