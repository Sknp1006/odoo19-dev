<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Going live


Once all the web design and development work finished, it's time to deploy it on a development or
production database.


# Module import


## Odoo SaaS


Follow these steps the first time you import a module:

#. Create a ZIP file of your module.
#. Connect to the project database.
#. Enable the [developer mode](developer-mode).
#. Go to **Apps**, search for `base_import_module`, and install it if necessary.
#. Click on **Import Module** in the menu.
#. Upload your ZIP file, tick **Force init**, and click the **Import App** button.

> [Image: going_live/screenshot-import-module.png]

If you need to re-import a module after making some changes, follow the same steps, but before
importing the module, open the developer menu and select **Become Superuser**. To leave the
Superuser mode, log out and log back in.

> **Important:** - Don't forget to untick **Force init** if you import a module for the second time. Otherwise, existing data might be lost. ([Related to noupdate=1](website_themes/pages/theme_pages/noupdate)). - The ZIP file size must be less than 50 MB.

> **See also:** - `Odoo eLearning: Register a Free Domain Name <https://www.odoo.com/slides/slide/register-a-free-domain-name-1663>`_


## Odoo.sh


Go to **Apps** and click on **Update Apps List** in the menu. Search for your module
in the list and install it.

> **See also:** [Introduction to Odoo.sh](../../../administration/odoo_sh)


# What's next?


After importing and installing the module and before going live, make sure to check the SEO and
redirects as well as your domain name.

> **See also:** **SEO & Redirects** - [/applications/websites/website/structure/seo](/applications/websites/website/structure/seo) - [website/pages/URL-redirection](website/pages/URL-redirection) **Domain name** - [domain-name/existing](domain-name/existing)