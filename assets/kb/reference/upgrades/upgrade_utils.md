<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
::: {role="main"}
::: {#upgrade-utils .section}
# Upgrade utils

[Upgrade utils](https://github.com/odoo/upgrade-util/){.reference .external} is a library that contains helper functions to facilitate the writing of upgrade scripts. This library, used by Odoo for the upgrade scripts of standard modules, provides reliability and helps speed up the upgrade process:

-   The helper functions help make sure the data is consistent in the database.

-   It takes care of indirect references of the updated records.

-   Allows calling functions and avoid writing code, saving time and reducing development risks.

-   Helpers allow to focus on what is important for the upgrade and not think of details.
:::

::: {#installation .section}
## Installation

Clone the [Upgrade utils repository](https://github.com/odoo/upgrade-util/){.reference .external} locally and start [`odoo`{.o_code .docutils .literal .notranslate}]{.pre} with the [`src`{.o_code .docutils .literal .notranslate}]{.pre} directory prepended to the [`--upgrade-path`{.o_code .docutils .literal .notranslate}]{.pre} option.

::: {.highlight-console .notranslate}
::: highlight
    $ ./odoo-bin --upgrade-path=/path/to/upgrade-util/src,/path/to/other/upgrade/script/directory [...]
:::
:::

On platforms where you do not manage Odoo yourself, you can install this library via [`pip`{.o_code .docutils .literal .notranslate}]{.pre}:

::: {.highlight-console .notranslate}
::: highlight
    $ python3 -m pip install git+https://github.com/odoo/upgrade-util@master
:::
:::

On [Odoo.sh](https://www.odoo.sh/){.reference .external} it is recommended to add it to the [`requirements.txt`{.file .o_code .docutils .literal .notranslate}]{.pre} of the custom repository. For this, add the following line inside the file:

::: {.highlight-default .notranslate}
::: highlight
    odoo_upgrade @ git+https://github.com/odoo/upgrade-util@master
:::
:::
:::

::: {#using-upgrade-utils .section}
## Using upgrade utils

Once installed, the following packages are available for the upgrade scripts:

-   [`odoo.upgrade.util`{.xref .py .py-mod .o_code .docutils .literal .notranslate}]{.pre}: the helper itself.

-   [`odoo.upgrade.testing`{.xref .py .py-mod .o_code .docutils .literal .notranslate}]{.pre}: base TestCase classes.

To use it in upgrade scripts, simply import it:

::: {.highlight-python .notranslate}
::: highlight
    from odoo.upgrade import util


```python
def migrate(cr, version):
   # Rest of the script
```

:::
:::

Now, the helper functions are available to be called through [`util`{.o_code .docutils .literal .notranslate}]{.pre}.
:::

::: {#util-functions .section}
## Util functions

Upgrade utils provides many useful functions to ease the upgrade process. Here, we describe some of the most useful ones. Refer to the [util folder](https://github.com/odoo/upgrade-util/tree/master/src/util){.reference .external} for the comprehensive declaration of helper functions.

::: {.alert .alert-primary}
> **Note:** The [`cr`{.xref .py .py-attr .o_code .docutils .literal .notranslate}]{.pre} parameter in util functions always refers to the database cursor. Pass the one received as a parameter in [[`migrate()`{.xref .py .py-meth .o_code .docutils .literal .notranslate}]{.pre}](upgrade_scripts.html#migrate "migrate"){.reference .internal}. Not all functions need this parameter.
:::
:::

::: {#module-odoo.upgrade.util.modules .section}
[]{#modules}

### Modules

Utility functions for module-level operations.

In most cases module operations (rename, merge, remove, ...) should be performed in a [`base`{.o_code .docutils .literal .notranslate}]{.pre} script. The reason is that once the [`base`{.o_code .docutils .literal .notranslate}]{.pre} module is upgraded, all the information regarding modules should be already set in the DB for the upgrade process to function correctly. The command line option [`--pre-upgrade-scripts`{.o_code .docutils .literal .notranslate}]{.pre} (available from Odoo 16) allows to run upgrade scripts *before* loading base. This is the recommended way to perform module operations after a major upgrade.

[[modules_installed]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[\*]{.pre}]{.o}[[modules]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L115){.reference .external}

:   Return whether *all* given modules are installed.

```
Parameters

:   **modules** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- names of the modules to check

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}

::: {.alert .alert-primary}
Note

In the context of upgrades a module is considered as installed if it is marked for upgrade, or for installation; even if they are not yet fully installed.
:::
```

```{=html}
<!-- -->
```

[[module_installed]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[module]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L140){.reference .external}

:   Return whether a module is installed.

```
Parameters

:   **module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to check

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}

See [[`modules_installed()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.modules.modules_installed "odoo.upgrade.util.modules.modules_installed"){.reference .internal}.
```

```{=html}
<!-- -->
```

[[uninstall_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[module]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L152){.reference .external}

:   Uninstall and remove all records owned by a module.

```
Parameters

:   **module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to uninstall
```

```{=html}
<!-- -->
```

[[uninstall_theme]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[theme]{.pre}]{.n}*, *[[base_theme]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L282){.reference .external}

:   Uninstall a theme module and remove it from websites.

```
Parameters

:   -   **theme** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the theme module to uninstall

    -   **base_theme** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- if not [`None`{.o_code .docutils .literal .notranslate}]{.pre}, unload first this base theme

::: {.alert .alert-warning}
Warning

This function can only be used in [`post-`{.o_code .docutils .literal .notranslate}]{.pre} scripts of [`website`{.o_code .docutils .literal .notranslate}]{.pre} module as it relies on the ORM.
:::

See [[`remove_theme()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.modules.remove_theme "odoo.upgrade.util.modules.remove_theme"){.reference .internal} and [[`uninstall_module()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.modules.uninstall_module "odoo.upgrade.util.modules.uninstall_module"){.reference .internal}.
```

```{=html}
<!-- -->
```

[[remove_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[module]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L319){.reference .external}

:   Completely remove a module.

```
This operation is equivalent to uninstall and removal of *all* references to the module - no trace of it is left in the database.

Parameters

:   **module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to remove

::: {.alert .alert-warning}
Warning

Since this function removes *all* data associated to the module. Ensure to reassign records before calling this function.
:::
```

```{=html}
<!-- -->
```

[[remove_theme]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[theme]{.pre}]{.n}*, *[[base_theme]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L349){.reference .external}

:   Uninstall a theme module.

```
::: {.alert .alert-warning}
Warning

This function can only be used in [`post-`{.o_code .docutils .literal .notranslate}]{.pre} scripts.
:::

See [[`remove_module()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.modules.remove_module "odoo.upgrade.util.modules.remove_module"){.reference .internal} and [[`uninstall_theme()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.modules.uninstall_theme "odoo.upgrade.util.modules.uninstall_theme"){.reference .internal}.
```

```{=html}
<!-- -->
```

[[rename_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L387){.reference .external}

:   Rename a module and all references to it.

```
Parameters

:   -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- current name of the module to rename

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new name of the module to rename
```

```{=html}
<!-- -->
```

[[merge_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[into]{.pre}]{.n}*, *[[update_dependers]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L427){.reference .external}

:   Merge a module into another.

```
This function moves all references and records from the source module to the destination module.

::: {.alert .alert-warning}
Warning

This functions does not remove any record, but it removes xml_ids from the source module with a conflicting name in the destination module.
:::

Parameters

:   -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to be merged

    -   **into** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to merge into

    -   **update_dependers** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether the dependencies of modules that depend on [`old`{.o_code .docutils .literal .notranslate}]{.pre} are updated
```

```{=html}
<!-- -->
```

[[force_install_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[module]{.pre}]{.n}*, *[[if_installed]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[reason]{.pre}]{.n}[[=]{.pre}]{.o}[[\'it]{.pre} [has]{.pre} [been]{.pre} [explicitly]{.pre} [asked]{.pre} [for\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L584){.reference .external}

:   Force the ORM to install a module.

```
Parameters

:   -   **module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module to install

    -   **if_installed** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- only force the install when these modules are already installed

Return str

:   the *new* state of the module
```

```{=html}
<!-- -->
```

[[force_upgrade_of_fresh_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[module]{.pre}]{.n}*, *[[init]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L1027){.reference .external}

:   Force the execution of upgrade scripts for a module that is being installed.

```
Standard Odoo doesn't run upgrade scripts when a module is being installed. This makes sense because, technically speaking, the module is not being upgraded. Still, it happens that a (new) module needs to perform some operations for it to be correctly installed, like grabbing data from another module. This is common when a module is functionally *split* into several ones.

Parameters

:   -   **module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module for which to force the execution of upgrade scripts

    -   **init** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to set the module to be in *init* mode

Being in init mode has the side effect of not respecting noupdate flags, in XML file nor in [`ir_model_data`{.o_code .docutils .literal .notranslate}]{.pre}.
```

```{=html}
<!-- -->
```

[[move_model]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[from_module]{.pre}]{.n}*, *[[to_module]{.pre}]{.n}*, *[[move_data]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[keep]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L1171){.reference .external}

:   Move a model from one module to another.

```
Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model to move

    -   **from_module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module where the model is originally defined

    -   **to_module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the destination module where the model is to be moved

    -   **move_data** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to also update [`ir_model_data`{.o_code .docutils .literal .notranslate}]{.pre} for records of the model

    -   **keep** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of XML ids to keep - not move

This function can be called for moving overrides of a model to another module. As it cannot distinguish between source model or inherited model, it raises an exception if the destination module isn't installed.
```

:::

::: {#module-odoo.upgrade.util.models .section}
[]{#models}

### Models

Utility functions for modifying models.

Model operations are best done in [`pre-`{.o_code .docutils .literal .notranslate}]{.pre} script of the involved modules.

[[remove_model]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[drop_table]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[ignore_m2m]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L64){.reference .external}

:   Remove a model and its references from the database.

```
Some required indirect references to the model are replaced by the *unknown model* - an empty model that serves as placeholder for gone models.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model to remove

    -   **drop_table** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to drop the table of this model

    -   **ignore_m2m** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of m2m tables to ignore - not removed, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to ignore (keep) all m2m tables
```

```{=html}
<!-- -->
```

[[rename_model]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[rename_table]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[ignored_m2ms]{.pre}]{.n}[[=]{.pre}]{.o}[[\'ALL_BEFORE_18_1\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L314){.reference .external}

:   Rename a model.

```sql
Updates all references to the model name in the DB.

If table rename is requested, from saas\~18.1+, m2m table are updated too, unless ignored. In older versions, m2m tables are skipped unless an empty list is passed.

Parameters

:   -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- current model name

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new model name

    -   **rename_table** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to also rename the table of the model

    -   **ignored_m2ms** -- m2m tables to skip. Defaults to [`"ALL_BEFORE_18_1"`{.o_code .docutils .literal .notranslate}]{.pre}, which skips all in Odoo 18 or below, none in saa\~18.1+. For all versions, if the value is not the default, skip only the specified m2m tables.
```

```{=html}
<!-- -->
```

[[merge_model]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[source]{.pre}]{.n}*, *[[target]{.pre}]{.n}*, *[[drop_table]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[fields_mapping]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[ignore_m2m]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L454){.reference .external}

:   Merge a model into another one.

```
This function moves all the references from [`source`{.o_code .docutils .literal .notranslate}]{.pre} model into [`target`{.o_code .docutils .literal .notranslate}]{.pre} model and *removes* [`source`{.o_code .docutils .literal .notranslate}]{.pre} model and its references. By default, only the fields with the same name in both models are moved from source to target, optionally a mapping with differently named fields can be provided.

::: {.alert .alert-warning}
Warning

This function does not move the records from [`source`{.o_code .docutils .literal .notranslate}]{.pre} model to [`target`{.o_code .docutils .literal .notranslate}]{.pre} model.
:::

Parameters

:   -   **source** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model to be merged

    -   **target** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the destination model to merge into

    -   **drop_table** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to drop the table of the source model

    -   **fields_mapping** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- mapping of field names from source to target model, when [`None`{.o_code .docutils .literal .notranslate}]{.pre} only fields with same name are moved

    -   **ignore_m2m** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of m2m tables ignored to remove from source model.
```

```{=html}
<!-- -->
```

[[remove_inherit_from_model]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[inherit]{.pre}]{.n}*, *[[keep]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[with_inherit_parents]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[skip_update_references]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L596){.reference .external}

:   Remove [`inherit`{.o_code .docutils .literal .notranslate}]{.pre} from [`model`{.o_code .docutils .literal .notranslate}]{.pre}.

```
This function removes all fields inherited via [`inherit`{.o_code .docutils .literal .notranslate}]{.pre} from a [`model`{.o_code .docutils .literal .notranslate}]{.pre} and all its descendant models. All fields from the inherit, including those from its parent models are also removed, unless [`with_inherit_parents`{.o_code .docutils .literal .notranslate}]{.pre} mode is unset. In such case only fields from [`inherit`{.o_code .docutils .literal .notranslate}]{.pre} are removed, excluding fields in its parents. Fields listed in [`keep`{.o_code .docutils .literal .notranslate}]{.pre} are never removed. If some descendants from [`model`{.o_code .docutils .literal .notranslate}]{.pre} are listed in [`skip_inherit`{.o_code .docutils .literal .notranslate}]{.pre} they will keep the fields from [`inherit`{.o_code .docutils .literal .notranslate}]{.pre}.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model from which to remove the inherit

    -   **inherit** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the inherited model (or mixin) to remove

    -   **keep** ([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- tuple with field names to keep

    -   **skip_inherit** ([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of descendant models of [`model`{.o_code .docutils .literal .notranslate}]{.pre} to not process

    -   **with_inherit_parents** (*boolean*) -- if unset, remove fields coming from [`inherit`{.o_code .docutils .literal .notranslate}]{.pre} only, keeping all fields from its parents

    -   **skip_update_references** ([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* *\"\*\"*) -- field names whose references should not be updated upon deletion. Use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} for all fields.
```

:::

::: {#module-odoo.upgrade.util.fields .section}
[]{#fields}

### Fields

Utility functions for modifying model fields.

Field operations are best done in [`pre-`{.o_code .docutils .literal .notranslate}]{.pre} script of the involved modules. In some cases a preliminary operation could be done in pre and finished in post. A common example is to remove a field in pre- keeping its column, later used in post when the column is finally dropped.

[[remove_field]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[fieldname]{.pre}]{.n}*, *[[cascade]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[drop_column]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[keep_as_attachments]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[update_references]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L200){.reference .external}

:   Remove a field and its references from the database.

```
This function also removes the field from inheriting models, unless exceptions are specified in [`skip_inherit`{.o_code .docutils .literal .notranslate}]{.pre}. When the field is stored we can choose to not drop the column.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the field to remove

    -   **fieldname** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the field to remove

    -   **cascade** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether the field column(s) are removed in [`CASCADE`{.o_code .docutils .literal .notranslate}]{.pre} mode

    -   **drop_column** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether the field's column is dropped

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of inheriting models to skip the removal of the field, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to skip all

    -   **keep_as_attachments** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- for binary fields, whether the data should be kept as attachments

    -   **update_references** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to update all references. If [`False`{.o_code .docutils .literal .notranslate}]{.pre}, don't update dashboard, filters, export paths, domains, and relations for related fields.
```

```{=html}
<!-- -->
```

[[make_field_non_stored]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[field]{.pre}]{.n}*, *[[selectable]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L464){.reference .external}

:   Convert field to non-stored.

```
Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the field to convert

    -   **fieldname** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the field to convert

    -   **selectable** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether the field is still selectable, if True custom [`ir.filters`{.o_code .docutils .literal .notranslate}]{.pre} are not updated
```

```{=html}
<!-- -->
```

[[move_field_to_module]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[fieldname]{.pre}]{.n}*, *[[old_module]{.pre}]{.n}*, *[[new_module]{.pre}]{.n}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L505){.reference .external}

:   Move a field from one module to another.

```
This functions updates all references to a specific field, switching from the source module to the destination module. It avoid data removal after the registry is fully loaded. The field in inheriting models are also moved unless skipped.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the owner model of the field to move

    -   **fieldname** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the field to move

    -   **old_module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- source module name from which the field is moved

    -   **new_module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- target module name into which the field is moved

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of inheriting models for which the field is not to be moved, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to skip all
```

```{=html}
<!-- -->
```

[[rename_field]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[update_references]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[domain_adapter]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L546){.reference .external}

:   Rename a field and its references from [`old`{.o_code .docutils .literal .notranslate}]{.pre} to [`new`{.o_code .docutils .literal .notranslate}]{.pre} on the given [`model`{.o_code .docutils .literal .notranslate}]{.pre}.

```
The field is updated in all inheriting models, except for models specified in [`skip_inherit`{.o_code .docutils .literal .notranslate}]{.pre}.

This functions also updates references, indirect or direct ones, including filters, server actions, related fields, emails, dashboards, domains, and many more. See [[`update_field_usage()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.fields.update_field_usage "odoo.upgrade.util.fields.update_field_usage"){.reference .internal}

For the update of domains a special adapter function can be used. The default adapter just replaces [`old`{.o_code .docutils .literal .notranslate}]{.pre} by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in each domain leaf. Refer to [[`adapt_domains()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.domains.adapt_domains "odoo.upgrade.util.domains.adapt_domains"){.reference .internal} for information about domain adapters.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the field to rename

    -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- current name of the field to rename

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new name of the field to rename

    -   **update_references** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to update all references

    -   **domain_adapter** (*function*) -- adapter to use for domains, see [[`adapt_domains()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.domains.adapt_domains "odoo.upgrade.util.domains.adapt_domains"){.reference .internal}

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- models to skip when renaming the field in inheriting models, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to skip all
```

```{=html}
<!-- -->
```

[[invert_boolean_field]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L716){.reference .external}

:   Rename a boolean field and invert its value.

```{=html}
<!-- -->
```

[[convert_m2o_field_to_m2m]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[field]{.pre}]{.n}*, *[[new_name]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[m2m_table]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[col1]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[col2]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L800){.reference .external}

:   Convert a Many2one field to a Many2many.

```
It creates the relation table and fill it.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the field to convert

    -   **field** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- current name of the field to convert

    -   **new_name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new name of the field to convert. If not provide, it's [`field`{.o_code .docutils .literal .notranslate}]{.pre} with a trailing "s".

    -   **m2m_table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the relation table. Automatically generated if not provided.

    -   **col1** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the column referencing [`model`{.o_code .docutils .literal .notranslate}]{.pre}.

    -   **col2** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the column referencing the target of [`field`{.o_code .docutils .literal .notranslate}]{.pre}.
```

```{=html}
<!-- -->
```

[[change_field_selection_values]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[field]{.pre}]{.n}*, *[[mapping]{.pre}]{.n}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L1173){.reference .external}

:   Replace references of values of a selection field.

```
This function replaces all references to selection values according to a mapping. Domains are also updated.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the selection field to update

    -   **field** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the selection field to update

    -   **mapping** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}) -- selection values to update, key values are replaced by their corresponding values in the mapping

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of inheriting models to skip in the update of the selection values, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to skip all
```

```{=html}
<!-- -->
```

[[update_field_usage]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[domain_adapter]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L1354){.reference .external}

:   Replace all references to the field [`old`{.o_code .docutils .literal .notranslate}]{.pre} by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in different places.

```
Search in:

:   -   ir_filters

    -   ir_exports_line

    -   ir_act_server

    -   mail_alias

    -   ir_ui_view_custom (dashboard)

    -   sign_item_type

    -   sign_item

    -   domains (using [`domain_adapter`{.o_code .docutils .literal .notranslate}]{.pre})

    -   related fields

This function can be used to replace the usage of a field by another. Domains are updated using the [`domain_adapter`{.o_code .docutils .literal .notranslate}]{.pre}. By default the domain adapter just replaces [`old`{.o_code .docutils .literal .notranslate}]{.pre} by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in domain leaves. See [[`adapt_domains()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.domains.adapt_domains "odoo.upgrade.util.domains.adapt_domains"){.reference .internal} for more information about domain adapters.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the field

    -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- source name of the field to replace

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- target name of the field to set

    -   **domain_adapter** (*function*) -- adapter to use for domains, see [[`adapt_domains()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.domains.adapt_domains "odoo.upgrade.util.domains.adapt_domains"){.reference .internal}

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- models to skip when renaming the field in inheriting models, use [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} to skip all
```

:::

::: {#module-odoo.upgrade.util.records .section}
[]{#records}

### Records

Utility functions for record-level operations.

[[remove_view]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xml_id]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[view_id]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[silent]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[key]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L70){.reference .external}

:   Remove a view and all its descendants.

```
This function recursively deletes the given view and its inherited views, as long as they are part of a module. It will fail as soon as a custom view exists anywhere in the hierarchy. It also removes multi-website COWed views.

Parameters

:   -   **xml_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- optional, the xml_id of the view to remove

    -   **view_id** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- optional, the ID of the view to remove

    -   **silent** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to show in the logs disabled custom views

    -   **key** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- key used to detect multi-website COWed views, if [`None`{.o_code .docutils .literal .notranslate}]{.pre} then set to [`xml_id`{.o_code .docutils .literal .notranslate}]{.pre} if provided, otherwise set to the xml_id referencing the view with ID [`view_id`{.o_code .docutils .literal .notranslate}]{.pre} if any

::: {.alert .alert-warning}
Warning

Either [`xml_id`{.o_code .docutils .literal .notranslate}]{.pre} or [`view_id`{.o_code .docutils .literal .notranslate}]{.pre} must be set. Specifying both will raise an error.
:::
```

```{=html}
<!-- -->
```

[[edit_view]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[view_id]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[skip_if_not_noupdate]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[active]{.pre}]{.n}[[=]{.pre}]{.o}[[\'auto\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/../../../../../opt/homebrew/Cellar/python@3.12/3.12.13_2/Frameworks/Python.framework/Versions/3.12/lib/python3.12/contextlib.py#L195){.reference .external}

:   Context manager to edit a view's arch.

```
This function returns a context manager that may yield a parsed arch of a view as an [etree Element](https://lxml.de/tutorial.html#the-element-class){.reference .external}. Any changes done in the returned object will be written back to the database upon exit of the context manager, updating also the translated versions of the arch. Since the function may not yield, use [[`skippable_cm()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.misc.skippable_cm "odoo.upgrade.util.misc.skippable_cm"){.reference .internal} to avoid errors.

::: {.highlight-python .notranslate}
::: highlight
    with util.skippable_cm(), util.edit_view(cr, "xml.id") as arch:
        arch.attrib["string"] = "My Form"
:::
:::

To select the target view to edit use either [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} or [`view_id`{.o_code .docutils .literal .notranslate}]{.pre}, not both.

When the view is identified by [`view_id`{.o_code .docutils .literal .notranslate}]{.pre}, the arch is always yielded if the view exists, with disregard to any [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag it may have associated. When [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} is set, if the view [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag is [`False`{.o_code .docutils .literal .notranslate}]{.pre} then the arch will not be yielded *unless* [`skip_if_not_noupdate`{.o_code .docutils .literal .notranslate}]{.pre} is set to [`False`{.o_code .docutils .literal .notranslate}]{.pre}. If [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} is [`True`{.o_code .docutils .literal .notranslate}]{.pre}, the view will be yielded for edit.

If the [`active`{.o_code .docutils .literal .notranslate}]{.pre} argument is [`True`{.o_code .docutils .literal .notranslate}]{.pre} or [`False`{.o_code .docutils .literal .notranslate}]{.pre}, the [`active`{.o_code .docutils .literal .notranslate}]{.pre} flag of the view will be set accordingly.

::: {.alert .alert-primary}
Note

If [`active`{.o_code .docutils .literal .notranslate}]{.pre} is "auto" (default value), the view will be activated if selected via [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} and left untouched if selected via [`view_id`{.o_code .docutils .literal .notranslate}]{.pre}.
:::

Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- optional, xml_id of the view edit

    -   **view_id** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- optional, ID of the view to edit

    -   **skip_if_not_noupdate** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to force the edit of views requested via [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} parameter even if they are flagged as [`noupdate=True`{.o_code .docutils .literal .notranslate}]{.pre}, ignored if [`view_id`{.o_code .docutils .literal .notranslate}]{.pre} is set

    -   **active** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external} *or* *\"auto\"*) -- active flag value to set. Unchanged when [`None`{.o_code .docutils .literal .notranslate}]{.pre}.

Returns

:   a context manager that yields the parsed arch, upon exit the context manager writes back the changes.
```

```{=html}
<!-- -->
```

[[remove_record]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[name]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L358){.reference .external}

:   Remove a record and its references corresponding to the given [[xml_id]{.xref .std .std-term}](../../glossary.html#term-external-identifier){.reference .internal}.

```
Parameters

:   **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- record xml_id, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}
```

```{=html}
<!-- -->
```

[[is_changed]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*, *[[interval]{.pre}]{.n}[[=]{.pre}]{.o}[[\'1]{.pre} [minute\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L588){.reference .external}

:   Return whether a record was changed.

```
This function checks if a record was changed before the current upgrade start time. See [`upgrade-util/src/base/0.0.0/pre-00-upgrade-start.py`{.file .o_code .docutils .literal .notranslate}]{.pre}

This utility will return a false positive on xmlids of records that match the following conditions:

> <div>
>
> -   Have been updated in an upgrade preceding the current one
>
> -   Have not been updated in the current upgrade
>
> </div>

If the [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} doesn't exist in the DB this function returns [`None`{.o_code .docutils .literal .notranslate}]{.pre}.

Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} of the record to check

    -   **interval** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- SQL interval, a record is considered as changed if [`write_date`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`>`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`create_date`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`+`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`interval`{.o_code .docutils .literal .notranslate}]{.pre}

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external} or [None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[if_unchanged]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*, *[[callback]{.pre}]{.n}*, *[[interval]{.pre}]{.n}[[=]{.pre}]{.o}[[\'1]{.pre} [minute\']{.pre}]{.default_value}*, *[[\*\*]{.pre}]{.o}[[kwargs]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L632){.reference .external}

:   Run [`callback`{.o_code .docutils .literal .notranslate}]{.pre} if a record is unchanged.

```
This function will run a [`callback`{.o_code .docutils .literal .notranslate}]{.pre} when the referred record is unchanged. The [`xmlid`{.o_code .docutils .literal .notranslate}]{.pre} and any extra parameter, but not [`interval`{.o_code .docutils .literal .notranslate}]{.pre}, will be passed to the [`callback`{.o_code .docutils .literal .notranslate}]{.pre}. In case the record was changed it will be marked as [`noupdate=True`{.o_code .docutils .literal .notranslate}]{.pre}. See also [[`is_changed()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.records.is_changed "odoo.upgrade.util.records.is_changed"){.reference .internal} and [[`force_noupdate()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.records.force_noupdate "odoo.upgrade.util.records.force_noupdate"){.reference .internal}.

This function is useful to take an action *only* when a record hasn't been updated, a common example is to force an update from XML even if the record was [`noupdate=True`{.o_code .docutils .literal .notranslate}]{.pre}

::: {.highlight-python .notranslate}
::: highlight
    util.if_unchanged(cr, "mymodule.myrecord", util.update_record_from_xml)
:::
:::

Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- xml_id of the record to check

    -   **callback** (*function*) -- callback to execute in case the record was *not* changed, all extra parameters to this function are passed to the callback

    -   **interval** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- interval after [`create_date`{.o_code .docutils .literal .notranslate}]{.pre} on which a record is considered as \_changed\_, see [`is_changed()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}
```

```{=html}
<!-- -->
```

[[rename_xmlid]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[noupdate]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[on_collision]{.pre}]{.n}[[=]{.pre}]{.o}[[\'fail\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L751){.reference .external}

:   Rename an [[external identifier]{.xref .std .std-term}](../../glossary.html#term-external-identifier){.reference .internal} ([`xml_id`{.o_code .docutils .literal .notranslate}]{.pre}) of a record.

```
A rename cannot happen when the target name already exists on the database. In such cases there are two options to control how this function behaves:

-   [`fail`{.o_code .docutils .literal .notranslate}]{.pre}: raise an exception and prevent renaming

-   [`merge`{.o_code .docutils .literal .notranslate}]{.pre}: rename the external identifier, remove the old one, and *replace* references. See [[`replace_record_references_batch()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.records.replace_record_references_batch "odoo.upgrade.util.records.replace_record_references_batch"){.reference .internal}

::: {.alert .alert-primary}
Note

This function does not remove records, it only updates xml_ids.
:::

Parameters

:   -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- current xml_id of the record, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new xml_id of the record, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **noupdate** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- value to set on the [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag of the xml_id, ignored if [`None`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **on_collision** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- how to proceed if the xml_id already exists, the options are [`merge`{.o_code .docutils .literal .notranslate}]{.pre} or [`fail`{.o_code .docutils .literal .notranslate}]{.pre} (default)

Returns

:   the ID of the record referenced by the *new* xml_id, [`None`{.o_code .docutils .literal .notranslate}]{.pre} when the record doesn't exist

Return type

:   [int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external} or [None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[ref]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L901){.reference .external}

:   Return the id corresponding to the given [[xml_id]{.xref .std .std-term}](../../glossary.html#term-external-identifier){.reference .internal}.

```
Parameters

:   **xml_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- record xml_id, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

Returns

:   ID of the referenced record, [`None`{.o_code .docutils .literal .notranslate}]{.pre} if not found.

Return type

:   [int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external} or [None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[refs]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlids]{.pre}]{.n}*, *[[strict]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L912){.reference .external}

:   Return a mapping of xmlid -\> res_id for the given list of xmlids.

```
Parameters

:   -   **xmlids** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}) -- list of fully qualified xml_ids, each under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **strict** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- if [`True`{.o_code .docutils .literal .notranslate}]{.pre}, only include xmlids that exist in the database.

Returns

:   dict mapping each xmlid to its res_id; missing xmlids map to [`None`{.o_code .docutils .literal .notranslate}]{.pre} unless [`strict=True`{.o_code .docutils .literal .notranslate}]{.pre}, in which case they are omitted from the result.

Return type

:   [dict](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[force_noupdate]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*, *[[noupdate]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[warn]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L928){.reference .external}

:   Update the [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag of a record.

```
Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- record xml_id, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **noupdate** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- value to set on the [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag

    -   **warn** -- whether to output a warning in the logs when the flag was switched from [`True`{.o_code .docutils .literal .notranslate}]{.pre} to [`False`{.o_code .docutils .literal .notranslate}]{.pre}
```

```{=html}
<!-- -->
```

[[ensure_xmlid_match_record]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[values]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L956){.reference .external}

:   Ensure an xml_id references a record with specific values.

```
This function ensures the record pointed by an xml_id matches the values for the fields specified in the [`values`{.o_code .docutils .literal .notranslate}]{.pre} parameter. When the xmlid exist but it points to a record that doesn't match the values, the xmlid is updated to point to a record that matches the values if one is found. If the xmlid doesn't exist, it is created with the found record. When no matching record is found, nothing is done. In all cases the referenced record, after a possible update, of the xml_id is returned.

Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- record xml_id, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- model name of the record

    -   **values** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}) --

        mapping of field names to values the record must fulfill

        ::: {.alert .alert-success}
        Example

        ::: {.highlight-python .notranslate}
        ::: highlight
            values = {"id": 123}
            values = {"name": "INV/2024/0001", "company_id": 1}
        :::
        :::
        :::

Returns

:   the ID of the matched record, [`None`{.o_code .docutils .literal .notranslate}]{.pre} if no record found

Return type

:   [int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external} or [None](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}

::: {.alert .alert-tip}
Tip

This function is useful when migrating in-database records into a custom module, to create the xml_ids before the module is updated and avoid duplication.
:::
```

```{=html}
<!-- -->
```

[[update_record_from_xml]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[xmlid]{.pre}]{.n}*, *[[reset_write_metadata]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[force_create]{.pre}]{.n}[[=]{.pre}]{.o}[[AUTO]{.pre}]{.default_value}*, *[[from_module]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[reset_translations]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[ensure_references]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[fields]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1052){.reference .external}

:   Update a record based on its definition in the [[Data Files]{.doc}](../backend/data.html){.reference .internal}.

```
This function ignores the [`noupdate`{.o_code .docutils .literal .notranslate}]{.pre} flag on the record. It searches in all XML files from the manifest of the module in the xmlid, or the [`from_module`{.o_code .docutils .literal .notranslate}]{.pre} parameter if set, for a matching definition. When found, it forces the ORM to update the record as in the specs in the data file.

Optionally this function can reset the translations of some fields.

Parameters

:   -   **xmlid** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- record xml_id, under the format [`module.name`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **reset_write_metadata** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to update the [`write_date`{.o_code .docutils .literal .notranslate}]{.pre} of the record

    -   **force_create** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether the record is created if it does not exist. [`True`{.o_code .docutils .literal .notranslate}]{.pre} by default, unless [`fields`{.o_code .docutils .literal .notranslate}]{.pre} is not None.

    -   **from_module** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the module from which to update the record, necessary only when the specs are in a different module than the one in the xml_id

    -   **reset_translations** ([*set*](https://docs.python.org/3/library/stdtypes.html#set "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- field names whose translations get reset

    -   **ensure_references** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether referred records via [`ref`{.o_code .docutils .literal .notranslate}]{.pre} XML attributes should also be updated.

    -   **fields** ([*set*](https://docs.python.org/3/library/stdtypes.html#set "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- optional list of fields to include in the XML declaration. If set, all other fields will be ignored. When set, record won't be created if missing.

::: {.alert .alert-warning}
Warning

This functions uses the ORM, therefore it can only be used after **all** models referenced in the data specs of the record are already **loaded**. In practice this means that this function should be used in [`post-`{.o_code .docutils .literal .notranslate}]{.pre} or [`end-`{.o_code .docutils .literal .notranslate}]{.pre} scripts.
:::

::: {.alert .alert-primary}
Note

The standard behavior of ORM is to create the record if it doesn't exist, including its xml_id. That will happen on this function as well, unless [`force_create`{.o_code .docutils .literal .notranslate}]{.pre} is set to [`False`{.o_code .docutils .literal .notranslate}]{.pre}.
:::
```

```{=html}
<!-- -->
```

[[delete_unused]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[\*]{.pre}]{.o}[[xmlids]{.pre}]{.n}*, *[[\*\*]{.pre}]{.o}[[kwargs]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1316){.reference .external}

:   Remove unused records.

```
This function will remove records pointed by [`xmlids`{.o_code .docutils .literal .notranslate}]{.pre} only if they are not referenced from any table. For hierarchical records (like product categories), it verifies if the children marked as cascade removal are also not referenced. In which case the record and its children are all removed.

::: {.alert .alert-primary}
Note

The records that cannot be removed are set as [`noupdate=True`{.o_code .docutils .literal .notranslate}]{.pre}.
:::

Parameters

:   -   **xmlids** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of xml_ids to check for removal

    -   **deactivate** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to deactivate records that cannot be removed because they are referenced, [`False`{.o_code .docutils .literal .notranslate}]{.pre} by default

    -   **keep_xmlids** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to keep the xml_ids of records that cannot be removed. By default [`True`{.o_code .docutils .literal .notranslate}]{.pre} for versions up to 18.0, [`False`{.o_code .docutils .literal .notranslate}]{.pre} from [`saas~18.1`{.o_code .docutils .literal .notranslate}]{.pre} on.

    -   **include_m2m** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*) or* [*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- list of m2m tables to include in the search. [`"*"`{.o_code .docutils .literal .notranslate}]{.pre} for all.

Returns

:   list of ids of removed records, if any

Return type

:   [list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}([int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external})
```

```{=html}
<!-- -->
```

[[replace_record_references_batch]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[id_mapping]{.pre}]{.n}*, *[[model_src]{.pre}]{.n}*, *[[model_dst]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[replace_xmlid]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*, *[[ignores]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[parent_field]{.pre}]{.n}[[=]{.pre}]{.o}[[\'parent_id\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1498){.reference .external}

:   Replace all references to records.

```
This functions replaces *all* references, direct or indirect to records of [`model_src`{.o_code .docutils .literal .notranslate}]{.pre} by the corresponding records in the mapping. If the target model of the mapping is not the same as the source one, then [`model_dst`{.o_code .docutils .literal .notranslate}]{.pre} parameter must be set.

Parameters

:   -   **id_mapping** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}*(*[*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}*,* [*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}*)*) -- mapping of IDs to replace, key value is replaced by the mapped value

    -   **model_src** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the source model of the records to replace

    -   **model_dst** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the target model of the records to replace, if [`None`{.o_code .docutils .literal .notranslate}]{.pre} the target is assumed the same as the source

    -   **replace_xmlid** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to replace the references in xml_ids pointing to the source records

    -   **ignores** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of **table** names to skip when updating the referenced values

Paream str parent_field

:   when the target and source model are the same, and the model table has [`parent_path`{.o_code .docutils .literal .notranslate}]{.pre} column, this field will be used to update it.
```

```{=html}
<!-- -->
```

[[replace_in_all_jsonb_values]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[extra_filter]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1862){.reference .external}

:   Replace values in JSONB columns.

```
This function replaces [`old`{.o_code .docutils .literal .notranslate}]{.pre} by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in JSONB values. It is useful for replacing values in *all* translations of translated fields.

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table name where the values are to be replaced

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column name where the values are to be replaced

    -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- original value to replace, can be a simple term (str) or a Postgres regular expression wrapped by [[`PGRegexp`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.PGRegexp "odoo.upgrade.util.pg.PGRegexp"){.reference .internal}

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new value to set, can be a simple term or a expression using [`<number>`{.o_code .docutils .literal .notranslate}]{.pre} notation to refer to *captured groups* if [`old`{.o_code .docutils .literal .notranslate}]{.pre} is a regexp expression

    -   **extra_filter** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- extra [`WHERE`{.o_code .docutils .literal .notranslate}]{.pre} compatible clause to filter the values to update, must use the [`t`{.o_code .docutils .literal .notranslate}]{.pre} alias for the table, it can also include [`{parallel_filter}`{.o_code .docutils .literal .notranslate}]{.pre} to execute the query in parallel, see [[`explode_execute()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.explode_execute "odoo.upgrade.util.pg.explode_execute"){.reference .internal}
```

:::

::: {#module-odoo.upgrade.util.orm .section}
[]{#orm}

### ORM

Utility functions to perform operations via the ORM.

The functions on this module allow to use the ORM safely during upgrades. They enhance or patch the ORM such that it can handle high volumes of data in a performant way. In some cases totally different alternatives to the ORM's own functions are provided. The functions on this module work along the ORM of *all* supported versions.

[[env]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L56){.reference .external}

:   Create a new environment.

```
::: {.alert .alert-warning}
Warning

This function does *not* empty the cache maintained on the cursor for superuser with an empty environment. A call to [`invalidate_cache`{.o_code .docutils .literal .notranslate}]{.pre} may be necessary every time data is modified directly in the database.
:::

Returns

:   the new environment

Return type

:   [[`Environment`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](../backend/orm.html#odoo.api.Environment "odoo.api.Environment"){.reference .internal}
```

```{=html}
<!-- -->
```

[[get_inherit_model_names]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[model]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L232){.reference .external}

:   Get the names of the models the model directly or indirectly [`_inherit`{.o_code .docutils .literal .notranslate}]{.pre}.

```
Parameters

:   **model** -- recordset

Returns

:   the names of the models the model directly or indirectly [`_inherit`{.o_code .docutils .literal .notranslate}]{.pre}. If [`model._name`{.o_code .docutils .literal .notranslate}]{.pre} is not in the returned set, the model is defined once. [`base`{.o_code .docutils .literal .notranslate}]{.pre} is always in the returned set for non-[`base`{.o_code .docutils .literal .notranslate}]{.pre} models.

Return type

:   [list](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[recompute_fields]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[fields]{.pre}]{.n}*, *[[ids=None]{.pre}]{.n}*, *[[logger=\<Logger]{.pre} [odoo.upgrade.util.orm]{.pre} [(WARNING)\>]{.pre}]{.n}*, *[[chunk_size=256]{.pre}]{.n}*, *[[strategy=\'auto\']{.pre}]{.n}*, *[[query=None]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L272){.reference .external}

:   Recompute field values.

```
This function will recompute fields of a model restricted to a set of records - or all. The re-computation is not done on all records at the same time. It is split in batches (chunks). This avoids performance issues, and, in the worse cases, failures due to [`MemoryError`{.o_code .docutils .literal .notranslate}]{.pre}. After each chunk is processed the data is sent back to the database according to one of the following strategies:

-   *flush*: use the [`flush`{.o_code .docutils .literal .notranslate}]{.pre} method of the ORM

-   *commit*: [`commit`{.o_code .docutils .literal .notranslate}]{.pre} the cursor - also flush

-   *auto*: pick the best alternative between the two above given the number of records to compute and the presence of tracked fields.

The *commit* strategy is less prone to cause a [`MemoryError`{.o_code .docutils .literal .notranslate}]{.pre} for a huge volume of data.

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model to recompute

    -   **fields** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of the name of the fields to recompute

    -   **ids** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}*) or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- list of the IDs of the records to recompute, when [`None`{.o_code .docutils .literal .notranslate}]{.pre} recompute *all* records, unless [`query`{.o_code .docutils .literal .notranslate}]{.pre} is also set (see below)

    -   **logger** ([[`logging.Logger`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](https://docs.python.org/3/library/logging.html#logging.Logger "(in Python v3.13)"){.reference .external}) -- logger used to report the progress

    -   **chunk_size** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- number of records per chunk - used to split the processing

    -   **strategy** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- strategy used to process the re-computation

    -   **query** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- query to get the IDs of records to recompute, it is an error to set both [`ids`{.o_code .docutils .literal .notranslate}]{.pre} and [`query`{.o_code .docutils .literal .notranslate}]{.pre}. Note that the processing will always happen in ascending order. If that is unwanted, you must use [`ids`{.o_code .docutils .literal .notranslate}]{.pre} instead.
```

```{=html}
<!-- -->
```

*[class]{.pre}[ ]{.w}*[[iter_browse]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[model]{.pre}]{.n}*, *[[\*]{.pre}]{.o}[[args]{.pre}]{.n}*, *[[\*\*]{.pre}]{.o}[[kw]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L351){.reference .external}

:   Iterate over recordsets.

```
The [`callable`{.o_code .docutils .literal .notranslate}]{.pre} object returned by this class can be used as an iterator that loads records by chunks (into a [`recordset`{.o_code .docutils .literal .notranslate}]{.pre}). After each chunk is exhausted their data is sent back to the database - flushed or committed - and a new chunk is loaded.

This class allows to run code like:

::: {.highlight-python .notranslate}
::: highlight
    for record in env['my.model'].browse(ids):
        record.field1 = val

    env['my.model'].browse(ids)._compute_field2()
    env['my.model'].create(values)
:::
:::

in a performant way while also avoiding [`MemoryError`{.o_code .docutils .literal .notranslate}]{.pre}, even when [`ids`{.o_code .docutils .literal .notranslate}]{.pre} or [`values`{.o_code .docutils .literal .notranslate}]{.pre} have millions of entries. The alternative using this class would be:

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    MyModel = util.env(cr)['my.model']
    for record in util.iter_browse(MyModel, ids):
        record.field1 = val

    util.iter_browse(MyModel, ids)._compute_field2()
    util.iter_browse(MyModel, ids).create(values)
:::
:::
:::

Parameters

:   -   **model** ([`odoo.model.Model`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}) -- the model to iterate

    -   **ids** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}*)*) -- list of IDs of the records to iterate

    -   **chunk_size** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- number of records to load in each iteration chunk, [`200`{.o_code .docutils .literal .notranslate}]{.pre} by default

    -   **yield_chunks** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- when iterating, yield records in chunks of [`chunk_size`{.o_code .docutils .literal .notranslate}]{.pre} instead of one by one. Default is [`False`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **logger** ([[`logging.Logger`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](https://docs.python.org/3/library/logging.html#logging.Logger "(in Python v3.13)"){.reference .external}) -- logger used to report the progress, by default [`_logger`{.xref .py .py-data .o_code .docutils .literal .notranslate}]{.pre}

    -   **strategy** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- whether to [`flush`{.o_code .docutils .literal .notranslate}]{.pre} or [`commit`{.o_code .docutils .literal .notranslate}]{.pre} on each chunk, default is [`flush`{.o_code .docutils .literal .notranslate}]{.pre}

Returns

:   the object returned by this class can be used to iterate, or call any model method, safely on millions of records.

See also [[`env()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.orm.env "odoo.upgrade.util.orm.env"){.reference .internal}

[[create]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[values]{.pre}]{.n}*, *[[\*\*]{.pre}]{.o}[[kw]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L469){.reference .external}

:   Create records.

    An alternative to the default [`create`{.o_code .docutils .literal .notranslate}]{.pre} method of the ORM that is safe to use to create millions of records.

    Parameters

    :   -   **values** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}*)*) -- list of values of the records to create

        -   **multi** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to use the multi version of [`create`{.o_code .docutils .literal .notranslate}]{.pre}, by default is [`True`{.o_code .docutils .literal .notranslate}]{.pre} from Odoo 12 and above
```

[]{#module-odoo.upgrade.util.domains .target}

[[normalize_domain]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[domain]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/domains.py#L62){.reference .external}

:   Return a normalized version of the domain.

```
The normalized version have all implicit '&' operators explicit. One property of normalized domain expressions is that they can be easily combined together as if they were single domain components.
```

```{=html}
<!-- -->
```

[[adapt_domains]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[model]{.pre}]{.n}*, *[[old]{.pre}]{.n}*, *[[new]{.pre}]{.n}*, *[[adapter]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[skip_inherit]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[force_adapt]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/domains.py#L403){.reference .external}

:   Replace [`old`{.o_code .docutils .literal .notranslate}]{.pre} by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in domains using [`model`{.o_code .docutils .literal .notranslate}]{.pre} and inheriting models.

```python
[`adapter`{.o_code .docutils .literal .notranslate}]{.pre} is a callback function to adapt leaves. Adapter functions must take three arguments and return a [domain](reference/orm/domains){.reference .external} that substitutes the original leaf. The arguments are:

-   [`leaf`{.o_code .docutils .literal .notranslate}]{.pre}: a domain leaf which is a [`tuple`{.o_code .docutils .literal .notranslate}]{.pre} of the form [`(left,`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`op,`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`right)`{.o_code .docutils .literal .notranslate}]{.pre}

-   [`in_or`{.o_code .docutils .literal .notranslate}]{.pre}: a boolean, when [`True`{.o_code .docutils .literal .notranslate}]{.pre} it means the leaf is part of an OR ([`"|"`{.o_code .docutils .literal .notranslate}]{.pre}) domain, otherwise it is part of an AND ([`"&"`{.o_code .docutils .literal .notranslate}]{.pre}) domain

-   [`negated`{.o_code .docutils .literal .notranslate}]{.pre}: a boolean, when [`True`{.o_code .docutils .literal .notranslate}]{.pre} it means that the leaf is negated ([`"!"`{.o_code .docutils .literal .notranslate}]{.pre})

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    def adapter(leaf, in_or, negated):
        left, op, right = leaf
        ok, ko = (1, 2) if not negated else (2, 1)
        if op == "="
            return [(left, "=", ok)]
        elif op == "!=":
            return [(left, "=", ko)]
        return [leaf]
:::
:::
:::

[`adapter`{.o_code .docutils .literal .notranslate}]{.pre} is called only on leaves that use the [`old`{.o_code .docutils .literal .notranslate}]{.pre} field of [`model`{.o_code .docutils .literal .notranslate}]{.pre} as **last** part of the [`left`{.o_code .docutils .literal .notranslate}]{.pre} part of leaves, unless [`force_adapt`{.o_code .docutils .literal .notranslate}]{.pre} is [`True`{.o_code .docutils .literal .notranslate}]{.pre}. In the latter case the adapter is called if the field appears anywhere in the path, useful for relational fields only.

The domains returned by an adapter do not need to have the [`old`{.o_code .docutils .literal .notranslate}]{.pre} field replaced by [`new`{.o_code .docutils .literal .notranslate}]{.pre} in the [`left`{.o_code .docutils .literal .notranslate}]{.pre} part of the input leaf. The replace will be done anyway to the whole domain returned by the adapter. The usual purpose of the [`adapter`{.o_code .docutils .literal .notranslate}]{.pre} is to modify the operator and the [`right`{.o_code .docutils .literal .notranslate}]{.pre} part of the input leaf. When [`adapter`{.o_code .docutils .literal .notranslate}]{.pre} is not set only the replacement takes place.

::: {.alert .alert-success}
Example

When replacing [`"field1"`{.o_code .docutils .literal .notranslate}]{.pre} by [`"field2"`{.o_code .docutils .literal .notranslate}]{.pre}, the following happens:

-   [`("foo.bar.baz.field1",`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`"=",`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`1)`{.o_code .docutils .literal .notranslate}]{.pre} gets adapted *only* if the record pointed to by [`foo.bar.baz`{.o_code .docutils .literal .notranslate}]{.pre} is of the requested [`model`{.o_code .docutils .literal .notranslate}]{.pre}.

-   [`("foo.field1.baz",`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`"=",`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`1)`{.o_code .docutils .literal .notranslate}]{.pre} is *not* adapted *even* if [`foo`{.o_code .docutils .literal .notranslate}]{.pre} points to [`model`{.o_code .docutils .literal .notranslate}]{.pre}, unless [`force_adapt`{.o_code .docutils .literal .notranslate}]{.pre} is [`True`{.o_code .docutils .literal .notranslate}]{.pre}, because [`field1`{.o_code .docutils .literal .notranslate}]{.pre} is not the last part of [`left`{.o_code .docutils .literal .notranslate}]{.pre} in this leaf.
:::

::: {.alert .alert-primary}
Note

This function will replace domains in all *standard* domain fields. Including filters, dashboards, and standard fields known to represent a domain.
:::

Parameters

:   -   **model** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the model for which to adapt the domains

    -   **old** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the field to be adapted

    -   **new** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the field that should replace [`old`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **adapter** (*function*) -- adapter for leaves

    -   **skip_inherit** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of inheriting model names to don't adapt (skip)

    -   **force_adapt** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- when [`True`{.o_code .docutils .literal .notranslate}]{.pre}, run the [`adapter`{.o_code .docutils .literal .notranslate}]{.pre} on all leaves having [`new`{.o_code .docutils .literal .notranslate}]{.pre} in [`left`{.o_code .docutils .literal .notranslate}]{.pre} part of the leaf (path), useful when deleting a field (in which case [`new`{.o_code .docutils .literal .notranslate}]{.pre} is ignored).
```

:::

::: {#module-odoo.upgrade.util.pg .section}
[]{#sql}

### SQL

Utility functions for interacting with PostgreSQL.

*[class]{.pre}[ ]{.w}*[[PGRegexp]{.pre}]{.sig-name .descname}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L57){.reference .external}

:   Wrapper for semantic meaning of parameters: this string is a Postgres regular expression.

```
See [[`replace_in_all_jsonb_values()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.records.replace_in_all_jsonb_values "odoo.upgrade.util.records.replace_in_all_jsonb_values"){.reference .internal}
```

```{=html}
<!-- -->
```

*[class]{.pre}[ ]{.w}*[[SQLStr]{.pre}]{.sig-name .descname}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L65){.reference .external}

:   Wrapper for semantic meaning of parameters: this string is a valid SQL snippet.

```
See [[`format_query()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.format_query "odoo.upgrade.util.pg.format_query"){.reference .internal}
```

```{=html}
<!-- -->
```

[[parallel_execute]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[queries]{.pre}]{.n}*, *[[logger=\<Logger]{.pre} [odoo.upgrade.util.pg]{.pre} [(WARNING)\>]{.pre}]{.n}*, *[[qualifier=\'queries\']{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L156){.reference .external}

:   Execute queries in parallel.

```
::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    util.parallel_execute(cr, [util.format_query(cr, "REINDEX TABLE {}", t) for t in tables])
:::
:::
:::

::: {.alert .alert-tip}
Tip

If looking to speedup a single query, see [[`explode_execute()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.explode_execute "odoo.upgrade.util.pg.explode_execute"){.reference .internal}.
:::

Parameters

:   -   **queries** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of queries to execute concurrently

    -   **logger** ([*Logger*](https://docs.python.org/3/library/logging.html#logging.Logger "(in Python v3.13)"){.reference .external}) -- logger used to report the progress

    -   **qualifier** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- qualifier of the queries. Used in the progression log

Returns

:   the sum of [`cr.rowcount`{.o_code .docutils .literal .notranslate}]{.pre} for each query run

Return type

:   [int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}

::: {.alert .alert-warning}
Warning

-   Due to the nature of [`cr.rowcount`{.o_code .docutils .literal .notranslate}]{.pre}, the return value of this function may represent an underestimate of the real number of affected records. For instance, when some records are deleted/updated as a result of an [`ondelete`{.o_code .docutils .literal .notranslate}]{.pre} clause, they won't be taken into account.

-   As a side effect, the cursor will be committed.
:::

::: {.alert .alert-primary}
Note

If a concurrency issue occurs, the *failing* queries will be retried sequentially.
:::
```

```{=html}
<!-- -->
```

[[format_query]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[query]{.pre}]{.n}*, *[[\*]{.pre}]{.o}[[args]{.pre}]{.n}*, *[[\*\*]{.pre}]{.o}[[kwargs]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L193){.reference .external}

:   Safely format a query.

```sql
The [`str`{.o_code .docutils .literal .notranslate}]{.pre} arguments to this function are assumed to be SQL identifiers. They are wrapped in double quotes before being expanded using [[`str.format()`{.xref .py .py-meth .o_code .docutils .literal .notranslate}]{.pre}](https://docs.python.org/3/library/stdtypes.html#str.format "(in Python v3.13)"){.reference .external}. Any other [psycopg2.sql.Composable](https://www.psycopg.org/docs/sql.html#psycopg2.sql.Composable){.reference .external} are also allowed. This includes [[`ColumnList`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.ColumnList "odoo.upgrade.util.pg.ColumnList"){.reference .internal}, see also [[`get_columns()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.get_columns "odoo.upgrade.util.pg.get_columns"){.reference .internal}

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    >>> util.format_query(cr, "SELECT {0} FROM {table}", "id", table="res_users")
    SELECT "id" FROM "res_users"
:::
:::
:::

Parameters

:   **query** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- query to format, can use brackets [`{}`{.o_code .docutils .literal .notranslate}]{.pre} as in [`str.format()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}
```

```{=html}
<!-- -->
```

[[explode_execute]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[query]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[alias=None]{.pre}]{.n}*, *[[bucket_size=10000]{.pre}]{.n}*, *[[logger=\<Logger]{.pre} [odoo.upgrade.util.pg]{.pre} [(WARNING)\>]{.pre}]{.n}*, *[[qualifier=\'queries\']{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L387){.reference .external}

:   Execute a query in parallel.

```sql
The query is split by buckets of ids, then processed in parallel by workers. If the query does not include the special [`{parallel_filter}`{.o_code .docutils .literal .notranslate}]{.pre} value, it is added to the last [`WHERE`{.o_code .docutils .literal .notranslate}]{.pre} clause, possibly also adding it if none found. When the query already has the filter nothing is done. The filter always expands to the splitting strategy. The split is done into buckets where no more than [`bucket_size`{.o_code .docutils .literal .notranslate}]{.pre} IDs are updated on each individual query.

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    util.explode_execute(
        cr,
        '''
        UPDATE res_users u
           SET active = False
         WHERE (u.login LIKE 'dummy' OR u.login = 'bob')
           AND {parallel_filter}
        ''',
        table="res_users"
        alias="u",
    )
:::
:::
:::

Parameters

:   -   **query** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- the query to execute.

    -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the *main* table of the query, used to split the processing

    -   **alias** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- alias used for the main table in the query

    -   **bucket_size** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- size of the buckets of ids to split the processing

    -   **logger** ([[`logging.Logger`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](https://docs.python.org/3/library/logging.html#logging.Logger "(in Python v3.13)"){.reference .external}) -- logger used to report the progress

    -   **qualifier** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- qualifier of the queries. Used in the progression log

Returns

:   the sum of [`cr.rowcount`{.o_code .docutils .literal .notranslate}]{.pre} for each query run

Return type

:   [int](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}

::: {.alert .alert-warning}
Warning

It's up to the caller to ensure the queries do not update the same records in different buckets. It is advised to never use this function for [`DELETE`{.o_code .docutils .literal .notranslate}]{.pre} queries on tables with self references due to the potential [`ON`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`DELETE`{.o_code .docutils .literal .notranslate}]{.pre} effects. For more details see [[`parallel_execute()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.parallel_execute "odoo.upgrade.util.pg.parallel_execute"){.reference .internal}.
:::
```

```{=html}
<!-- -->
```

[[column_exists]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L584){.reference .external}

:   Return whether a column exists.

```
Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table to check

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column to check

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[column_type]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*, *[[sized]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L595){.reference .external}

:   Return the type of a column, if it exists.

```
Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table to check

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column to check

Return type

:   SQL type of the column
```

```{=html}
<!-- -->
```

[[create_column]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*, *[[definition]{.pre}]{.n}*, *[[\*\*]{.pre}]{.o}[[kwargs]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L637){.reference .external}

:   Create a column.

```
This function will create the column only if it *doesn't* exist. It will log an error if the existing column has different type. If [`fk_table`{.o_code .docutils .literal .notranslate}]{.pre} is set, it will ensure the foreign key is setup, updating if necessary, with the right [`on_delete_action`{.o_code .docutils .literal .notranslate}]{.pre} if any is set.

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table of the new column

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the new column

    -   **definition** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column type of the new column

    -   **default** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- default value to set on the new column

    -   **fk_table** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- if the new column if a foreign key, name of the foreign table

    -   **on_delete_action** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- [`ON`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`DELETE`{.o_code .docutils .literal .notranslate}]{.pre} clause, default [`NO`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`ACTION`{.o_code .docutils .literal .notranslate}]{.pre}, only valid if the column is a foreign key.

Returns

:   whether the column was created

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[copy_column]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*, *[[new_name]{.pre}]{.n}[[=]{.pre}]{.o}[[AUTO]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L704){.reference .external}

:   Copy a column.

```
This function copies a column if it exists. It raises an error otherwise.

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table of the column

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the column

    -   **new_name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the new column, if not passed the original column name will be used with suffix [`_upg_copy`{.o_code .docutils .literal .notranslate}]{.pre}.

Returns

:   new column name

Return type

:   [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[alter_column_type]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[column]{.pre}]{.n}*, *[[type]{.pre}]{.n}*, *[[using=None]{.pre}]{.n}*, *[[where=None]{.pre}]{.n}*, *[[logger=\<Logger]{.pre} [odoo.upgrade.util.pg]{.pre} [(WARNING)\>]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L761){.reference .external}

:   Alter the type of a column.

```
Do it efficiently using a temporary column and parallel UPDATE queries.

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the affected table.

    -   **column** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the column to alter type.

    -   **type** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new type of the column.

    -   **using** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- SQL expression that define how to convert the value to the new type. The [`{0}`{.o_code .docutils .literal .notranslate}]{.pre} placeholder will be replaced by the column name.

    -   **where** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- used to restrict the values converted via [`using`{.o_code .docutils .literal .notranslate}]{.pre}.

    -   **logger** ([[`logging.Logger`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](https://docs.python.org/3/library/logging.html#logging.Logger "(in Python v3.13)"){.reference .external}) -- logger used to report the progress.
```

```{=html}
<!-- -->
```

[[remove_constraint]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[name]{.pre}]{.n}*, *[[cascade]{.pre}]{.n}[[=]{.pre}]{.o}[[False]{.pre}]{.default_value}*, *[[warn]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L863){.reference .external}

:   Remove a table constraint.

```
This function removes the constraint [`name`{.o_code .docutils .literal .notranslate}]{.pre} from [`table`{.o_code .docutils .literal .notranslate}]{.pre}. It also removes records from [`ir_model_constraint`{.o_code .docutils .literal .notranslate}]{.pre} and its xml_ids. It logs not found constraints.

::: {.alert .alert-primary}
Note

If there is no constraint [`name`{.o_code .docutils .literal .notranslate}]{.pre}, this function will attempt to remove [`{table}_{name}`{.o_code .docutils .literal .notranslate}]{.pre}, the latter is the default name the ORM uses for constraints created from [`_sql_constraints`{.o_code .docutils .literal .notranslate}]{.pre}.
:::

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table from where to remove the constraint

    -   **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the constraint to remove

    -   **cascade** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- cascade the constraint removal

    -   **warn** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- use warning level when logging not found constraints, otherwise use info level

Returns

:   whether the constraint was removed

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

*[class]{.pre}[ ]{.w}*[[ColumnList]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[list\_]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*, *[[quoted]{.pre}]{.n}[[=]{.pre}]{.o}[[()]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1113){.reference .external}

:   Encapsulate a list of elements that represent column names.

```
The resulting object can be rendered as string with leading/trailing comma or an alias.

Parameters

:   -   **list** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of column names

    -   **quoted** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of quoted column names, it must correspond with the [`list_`{.o_code .docutils .literal .notranslate}]{.pre} parameter

::: {.alert .alert-success}
Example

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> columns = ColumnList(["id", "field_Yx"], ["id", '"field_Yx"'])
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> list(columns)
    ['id', '"field_Yx"']
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> columns.using(alias="t").as_string(cr._cnx)
    '"t"."id", "t"."field_Yx"'
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> columns.using(leading_comma=True).as_string(cr._cnx)
    ', "id", "field_Yx"'
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> util.format_query(cr, "SELECT {} t.name FROM table t", columns.using(alias="t", trailing_comma=True))
    'SELECT "t"."id", "t"."field_Yx", t.name FROM table t'
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> columns = ColumnList.from_unquoted(cr, ["foo", "BAR"])
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> list(columns)
    ['"foo"', '"BAR"']
:::
:::

::: {.doctest .highlight-default .notranslate}
::: highlight
    >>> list(columns.iter_unquoted())
    ['foo', 'BAR']
:::
:::
:::

::: {.alert .alert-primary}
Note

This class is better used via [[`get_columns()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.get_columns "odoo.upgrade.util.pg.get_columns"){.reference .internal}
:::

*[classmethod]{.pre}[ ]{.w}*[[from_unquoted]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[list\_]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1171){.reference .external}

:   Build a ColumnList from a list of column names that may need quoting.

    Parameters

    :   **list** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of unquoted column names

[[using]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[leading_comma]{.pre}]{.n}[[=]{.pre}]{.o}[[KEEP_CURRENT]{.pre}]{.default_value}*, *[[trailing_comma]{.pre}]{.n}[[=]{.pre}]{.o}[[KEEP_CURRENT]{.pre}]{.default_value}*, *[[alias]{.pre}]{.n}[[=]{.pre}]{.o}[[KEEP_CURRENT]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1181){.reference .external}

:   Set up parameters to render this list as a string.

    Parameters

    :   -   **leading_comma** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to render a leading comma in front of this list

        -   **trailing_comma** ([*bool*](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}) -- whether to render a trailing comma

        -   **alias** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- alias of the table of the columns, no alias is added if set to [`None`{.o_code .docutils .literal .notranslate}]{.pre}

    Returns

    :   a copy of the list with the parameters set

    Return type

    :   [[`ColumnList`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.ColumnList "odoo.upgrade.util.pg.ColumnList"){.reference .internal}

[[iter_unquoted]{.pre}]{.sig-name .descname}[(]{.sig-paren}[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1220){.reference .external}

:   Iterate over the raw column names, non quoted.

    This is useful if the quoting is done outside this object. Also to get access to raw column names as in Postgres catalog.

    Returns

    :   an iterator for the raw column names
```

```{=html}
<!-- -->
```

[[get_columns]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[ignore]{.pre}]{.n}[[=]{.pre}]{.o}[[(\'id\',)]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1232){.reference .external}

:   Return a list of columns in a table.

```
Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table name whose columns are retrieved

    -   **ignore** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of column names to ignore in the returning list

Returns

:   a list of column names present in the table

Return type

:   [[`ColumnList`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.ColumnList "odoo.upgrade.util.pg.ColumnList"){.reference .internal}
```

```{=html}
<!-- -->
```

[[get_common_columns]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table1]{.pre}]{.n}*, *[[table2]{.pre}]{.n}*, *[[ignore]{.pre}]{.n}[[=]{.pre}]{.o}[[(\'id\',)]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1257){.reference .external}

:   Return a list of columns present in both tables.

```
Parameters

:   -   **table1** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- first table name whose columns are retrieved

    -   **table2** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- second table name whose columns are retrieved

    -   **ignore** ([*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- list of column names to ignore in the returning list

Returns

:   a list of column names present in both tables

Return type

:   [[`ColumnList`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.ColumnList "odoo.upgrade.util.pg.ColumnList"){.reference .internal}
```

```{=html}
<!-- -->
```

[[rename_table]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[old_table]{.pre}]{.n}*, *[[new_table]{.pre}]{.n}*, *[[remove_constraints]{.pre}]{.n}[[=]{.pre}]{.o}[[True]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1290){.reference .external}

:   Rename a table.

```
This function renames the table [`old_table`{.o_code .docutils .literal .notranslate}]{.pre} into [`new_table`{.o_code .docutils .literal .notranslate}]{.pre}, as well as its primary key (and sequence), indexes, and foreign keys.

Parameters

:   -   **old_table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- name of the table to rename

    -   **new_table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- new name of the table

Para bool remove_constraints

:   whether to remove the table constraints
```

```{=html}
<!-- -->
```

[[create_m2m]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[m2m]{.pre}]{.n}*, *[[fk1]{.pre}]{.n}*, *[[fk2]{.pre}]{.n}*, *[[col1]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*, *[[col2]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1436){.reference .external}

:   Ensure a m2m table exists or is created.

```
This function creates the table associated to a m2m field. If the table already exists, [`fixup_m2m()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre} is run on it. The table name can be generated automatically, applying the same logic of the ORM. In order to do so, use the value "auto" for the [`m2m`{.o_code .docutils .literal .notranslate}]{.pre} parameter.

Parameters

:   -   **m2m** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table name to create, if [`AUTO`{.xref .py .py-const .o_code .docutils .literal .notranslate}]{.pre} it is auto-generated

    -   **fk1** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- first foreign key table name

    -   **fk2** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- second foreign key table name

    -   **col1** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column referencing [`fk1`{.o_code .docutils .literal .notranslate}]{.pre}, defaults to [`"{fk1}_id"`{.o_code .docutils .literal .notranslate}]{.pre}

    -   **col2** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column referencing [`fk2`{.o_code .docutils .literal .notranslate}]{.pre}, defaults to [`"{fk2}_id"`{.o_code .docutils .literal .notranslate}]{.pre}

Returns

:   the name of the table just created/fixed-up

Return type

:   [str](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

*[class]{.pre}[ ]{.w}*[[named_cursor]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[itersize]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1774){.reference .external}

:   Server side cursor.

```
This class wraps a psycopg2 server-side cursor. It adds convenient methods like [`dictfetchmany`{.o_code .docutils .literal .notranslate}]{.pre} and [`dictfetchall`{.o_code .docutils .literal .notranslate}]{.pre}. It should be used as a context manager.

Server-side cursors are useful to fetch huge amounts of data from the DB by chunks while at the same time keep using the main upgrade cursor.

Parameters

:   **itersize** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- determines the number of rows fetched from PG at once.
```

```{=html}
<!-- -->
```

[[bulk_update_table]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[table]{.pre}]{.n}*, *[[columns]{.pre}]{.n}*, *[[mapping]{.pre}]{.n}*, *[[key_col]{.pre}]{.n}[[=]{.pre}]{.o}[[\'id\']{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1879){.reference .external}

:   Update table based on mapping.

```
Each [`mapping`{.o_code .docutils .literal .notranslate}]{.pre} entry defines the new values for the specified [`columns`{.o_code .docutils .literal .notranslate}]{.pre} for the row(s) whose [`key_col`{.o_code .docutils .literal .notranslate}]{.pre} value matches the key.

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    # single column update
    util.bulk_update_table(cr, "res_users", "active", {42: False, 27: True})

    # multi-column update
    util.bulk_update_table(
        cr,
        "res_users",
        ["active", "password"],
        {
            "admin": [True, "1234"],
            "demo": [True, "5678"],
        },
        key_col="login",
    )
:::
:::
:::

Parameters

:   -   **table** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- table to update.

    -   **columns** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external} *\|* [*list*](https://docs.python.org/3/library/stdtypes.html#list "(in Python v3.13)"){.reference .external}*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}*)*) -- columns spec for the update. It could be a single column name or a list of column names. The [`mapping`{.o_code .docutils .literal .notranslate}]{.pre} must match the spec.

    -   **mapping** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict "(in Python v3.13)"){.reference .external}) -- values to set, which must match the spec in [`columns`{.o_code .docutils .literal .notranslate}]{.pre}, following the **same** order

    -   **key_col** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- column used as key to get the values from [`mapping`{.o_code .docutils .literal .notranslate}]{.pre} during the update.

::: {.alert .alert-warning}
Warning

The values in the mapping will be casted to the type of the target column. This function is designed to update scalar values, avoid setting arrays or json data via the mapping.
:::
```

```{=html}
<!-- -->
```

*[class]{.pre}[ ]{.w}*[[query_ids]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[cr]{.pre}]{.n}*, *[[query]{.pre}]{.n}*, *[[itersize]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1952){.reference .external}

:   Iterator over ids returned by a query.

```
This allows iteration over a potentially huge number of ids without exhausting memory.

Parameters

:   -   **query** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- the query that returns the ids. It can be DML, e.g. [`UPDATE`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`table`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`WHERE`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`...`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`RETURNING`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`id`{.o_code .docutils .literal .notranslate}]{.pre}.

    -   **itersize** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- determines the number of rows fetched from PG at once, see [[`named_cursor()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.pg.named_cursor "odoo.upgrade.util.pg.named_cursor"){.reference .internal}.
```

:::

::: {#module-odoo.upgrade.util.misc .section}
[]{#misc}

### Misc

Miscellaneous standalone functions.

[[version_gte]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[version]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L99){.reference .external}

:   Return whether currently running Odoo version is greater or equal to [`version`{.o_code .docutils .literal .notranslate}]{.pre}.

```
This function is useful for conditional execution in an upgrade script that applies to multiple versions, e.g. [`0.0.0`{.o_code .docutils .literal .notranslate}]{.pre} scripts.

Parameters

:   **version** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- Odoo version, must follow the format [`[saas~]X.Y`{.o_code .docutils .literal .notranslate}]{.pre} where [`X`{.o_code .docutils .literal .notranslate}]{.pre} is the major Odoo version, [`saas~`{.o_code .docutils .literal .notranslate}]{.pre} is necessary only when [`Y`{.o_code .docutils .literal .notranslate}]{.pre} is nonzero

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[version_between]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[a]{.pre}]{.n}*, *[[b]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L115){.reference .external}

:   Return whether currently running Odoo version is in the range [`[a,b]`{.o_code .docutils .literal .notranslate}]{.pre}.

```
See also [[`version_gte()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.misc.version_gte "odoo.upgrade.util.misc.version_gte"){.reference .internal}

::: {.alert .alert-primary}
Note

The bounds are inclusive.
:::

Parameters

:   -   **a** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- Odoo version, lower bound

    -   **b** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- Odoo version, upper bound

Return type

:   [bool](https://docs.python.org/3/library/functions.html#bool "(in Python v3.13)"){.reference .external}
```

```{=html}
<!-- -->
```

[[expand_braces]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[s]{.pre}]{.n}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L180){.reference .external}

:   Expand braces in the input.

```
::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    >>> util.expand_braces("a_{this,that}_b")
    ['a_this_b', 'a_that_b']
:::
:::
:::

Parameters

:   **s** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) -- string to expand, must contain precisely one pair of braces.

Returns

:   expanded input
```

```{=html}
<!-- -->
```

[[import_script]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[path]{.pre}]{.n}*, *[[name]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L221){.reference .external}

:   Import an upgrade script.

```python
This function allows to import functions from other upgrade scripts into the current one.

::: {.alert .alert-success}
Example

In [`mymodule/15.0.1.0/pre-migrate.py`{.file .o_code .docutils .literal .notranslate}]{.pre}

::: {.highlight-python .notranslate}
::: highlight
    def my_util(cr):
        # do stuff
:::
:::

In [`myothermodule/16.0.1.0/post-migrate.py`{.file .o_code .docutils .literal .notranslate}]{.pre}

::: {.highlight-python .notranslate}
::: highlight
    from odoo.upgrade import util

    script = util.import_script("mymodule/15.0.1.0/pre-migrate.py")

    def migrate(cr, version):
        script.my_util(cr)  # reuse the function
:::
:::

This function returns a Python [`module`{.o_code .docutils .literal .notranslate}]{.pre}.

::: {.highlight-python .notranslate}
::: highlight
    >>> util.import_script("base/0.0.0/end-moved0.py", name="my-moved0")
    <module 'my-moved0' from '/home/odoo/src/upgrade-util/src/base/0.0.0/end-moved0.py'>
:::
:::
:::

Parameters

:   -   **path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external}) --

        relative path to the script to import in the form [`$module/$version/$script-name`{.o_code .docutils .literal .notranslate}]{.pre}

        ::: {.alert .alert-primary}
        Note

        The script must be available in the upgrade path.
        :::

    -   **name** ([*str*](https://docs.python.org/3/library/stdtypes.html#str "(in Python v3.13)"){.reference .external} *or* [*None*](https://docs.python.org/3/library/constants.html#None "(in Python v3.13)"){.reference .external}) -- name to assign to the returned module. When [`None`{.o_code .docutils .literal .notranslate}]{.pre}, a name is derived from [`path`{.o_code .docutils .literal .notranslate}]{.pre} to mirror the name set by Odoo (\>=16) when loading migration scripts: [`odoo.upgrade.<module>.<version>.<script>`{.o_code .docutils .literal .notranslate}]{.pre}.

Returns

:   a module created from the imported upgrade script
```

```{=html}
<!-- -->
```

[[skippable_cm]{.pre}]{.sig-name .descname}[(]{.sig-paren}[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/../../../../../opt/homebrew/Cellar/python@3.12/3.12.13_2/Frameworks/Python.framework/Versions/3.12/lib/python3.12/contextlib.py#L303){.reference .external}

:   Return a context manager to allow another context manager to not yield.

```
See [[`edit_view()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre}](#odoo.upgrade.util.records.edit_view "odoo.upgrade.util.records.edit_view"){.reference .internal} for an example usage.
```

```{=html}
<!-- -->
```

[[chunks]{.pre}]{.sig-name .descname}[(]{.sig-paren}*[[iterable]{.pre}]{.n}*, *[[size]{.pre}]{.n}*, *[[fmt]{.pre}]{.n}[[=]{.pre}]{.o}[[None]{.pre}]{.default_value}*[)]{.sig-paren}[[[]{.pre}]{.viewcode-link}](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L329){.reference .external}

:   Split [`iterable`{.o_code .docutils .literal .notranslate}]{.pre} into chunks of [`size`{.o_code .docutils .literal .notranslate}]{.pre} and wrap each chunk using [`fmt`{.o_code .docutils .literal .notranslate}]{.pre} function.

```
This function is useful for splitting huge input data into smaller chunks that can be processed independently.

::: {.alert .alert-success}
Example

::: {.highlight-python .notranslate}
::: highlight
    >>> list(chunks(range(10), 4, fmt=tuple))
    [(0, 1, 2, 3), (4, 5, 6, 7), (8, 9)]
    >>> ' '.join(chunks('abcdefghijklm', 3))
    'abc def ghi jkl m'
:::
:::
:::

Parameters

:   -   **iterable** (*iterable*) -- iterable object to split

    -   **size** ([*int*](https://docs.python.org/3/library/functions.html#int "(in Python v3.13)"){.reference .external}) -- chunk size

    -   **fmt** (*function*) -- function to apply to each chunk, when [`None`{.o_code .docutils .literal .notranslate}]{.pre} is passed [`fmt`{.o_code .docutils .literal .notranslate}]{.pre} becomes [`"".join`{.o_code .docutils .literal .notranslate}]{.pre} if [`iterable`{.o_code .docutils .literal .notranslate}]{.pre} is a string, otherwise [`iter`{.o_code .docutils .literal .notranslate}]{.pre}

Returns

:   a generator that iterates over the result of [`fmt`{.o_code .docutils .literal .notranslate}]{.pre} applied to each chunk
```

:::

::: {#testing-upgrade-scripts .section}
## Testing upgrade scripts
:::
:::

[Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/upgrades/upgrade_utils.rst){.o_git_link .d-none .d-lg-inline-block}