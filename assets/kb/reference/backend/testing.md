<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
::: {role="main"}
::: {#testing-odoo .section}
[]{#reference-testing}

# Testing Odoo

There are many ways to test an application. In Odoo, we have three kinds of tests

-   Python unit tests (see [Testing Python code](#testing-python-code){.reference .internal}): useful for testing model business logic

-   JS unit tests (see [Testing JS code](#testing-js-code){.reference .internal}): useful to test the javascript code in isolation

-   Tours (see [Integration Testing](#integration-testing){.reference .internal}): tours simulate a real situation. They ensures that the python and the javascript parts properly talk to each other.
:::

::: {#testing-python-code .section}
[]{#testing-python}

## Testing Python code

Odoo provides support for testing modules using [Python's unittest library](https://docs.python.org/3/library/unittest.html){.reference .external}.

To write tests, simply define a [`tests`{.o_code .docutils .literal .notranslate}]{.pre} sub-package in your module, it will be automatically inspected for test modules. Test modules should have a name starting with [`test_`{.o_code .docutils .literal .notranslate}]{.pre} and should be imported from [`tests/__init__.py`{.o_code .docutils .literal .notranslate}]{.pre}, e.g.

::: {.highlight-text .notranslate}
::: highlight
    your_module
    ├── ...
    ├── tests
    |   ├── __init__.py
    |   ├── test_bar.py
    |   └── test_foo.py
:::
:::

and [`__init__.py`{.o_code .docutils .literal .notranslate}]{.pre} contains:

::: {.highlight-default .notranslate}
::: highlight
    from . import test_foo, test_bar
:::
:::

::: {.alert .alert-warning}
> **Warning:** test modules which are not imported from [`tests/__init__.py`{.o_code .docutils .literal .notranslate}]{.pre} will not be run
:::

The test runner will simply run any test case, as described in the official [unittest documentation](https://docs.python.org/3/library/unittest.html){.reference .external}, but Odoo provides a number of utilities and helpers related to testing Odoo content (modules, mainly):

By default, tests are run once right after the corresponding module has been installed. Test cases can also be configured to run after all modules have been installed, and not run right after the module installation:

::: {.highlight-default .notranslate}
::: highlight
    # coding: utf-8
    from odoo.tests import HttpCase, tagged

```python
# This test should only be executed after all modules have been installed.
@tagged('-at_install', 'post_install')
class WebsiteVisitorTests(HttpCase):
  def test_create_visitor_on_tracked_page(self):
      Page = self.env['website.page']
```

:::
:::

The most common situation is to use [`TransactionCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre} and test a property of a model in each method:

::: {.highlight-default .notranslate}
::: highlight
    class TestModelA(TransactionCase):
        def test_some_action(self):
            record = self.env['model.a'].create({'field': 'value'})
            record.some_action()
            self.assertEqual(
                record.field,
                expected_field_value)

```
    # other tests...
```

:::
:::

::: {.alert .alert-primary}
> **Note:** Test methods must start with [`test_`{.o_code .docutils .literal .notranslate}]{.pre}
:::
:::

::: {#running-tests .section}
### Running tests

Tests are automatically run when installing or updating modules if [[`--test-enable`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-enable){.reference .internal} was enabled when starting the Odoo server.
:::

::: {#test-selection .section}
[]{#developer-reference-testing-selection}

### Test selection

In Odoo, Python tests can be tagged to facilitate the test selection when running tests.

Subclasses of [`odoo.tests.BaseCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre} (usually through [`TransactionCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre} or [`HttpCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}) are automatically tagged with [`standard`{.o_code .docutils .literal .notranslate}]{.pre} and [`at_install`{.o_code .docutils .literal .notranslate}]{.pre} by default.
:::

::: {#invocation .section}
#### Invocation

[[`--test-tags`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-tags){.reference .internal} can be used to select/filter tests to run on the command-line. It implies [[`--test-enable`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-enable){.reference .internal}, so it's not necessary to specify [[`--test-enable`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-enable){.reference .internal} when using [[`--test-tags`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-tags){.reference .internal}.

This option defaults to [`+standard`{.o_code .docutils .literal .notranslate}]{.pre} meaning tests tagged [`standard`{.o_code .docutils .literal .notranslate}]{.pre} (explicitly or implicitly) will be run by default when starting Odoo with [[`--test-enable`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-enable){.reference .internal}.

When writing tests, the [`tagged()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre} decorator can be used on **test classes** to add or remove tags.

The decorator's arguments are tag names, as strings.

::: {.alert .alert-danger}
> **Danger:** [`tagged()`{.xref .py .py-func .o_code .docutils .literal .notranslate}]{.pre} is a class decorator, it has no effect on functions or methods
:::

Tags can be prefixed with the minus ([`-`{.o_code .docutils .literal .notranslate}]{.pre}) sign, to *remove* them instead of add or select them e.g. if you don't want your test to be executed by default you can remove the [`standard`{.o_code .docutils .literal .notranslate}]{.pre} tag:

::: {.highlight-python .notranslate}
::: highlight
    from odoo.tests import TransactionCase, tagged

```python
@tagged('-standard', 'nice')
class NiceTest(TransactionCase):
    ...
```

:::
:::

This test will not be selected by default, to run it the relevant tag will have to be selected explicitly:

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags nice
:::
:::

Note that only the tests tagged [`nice`{.o_code .docutils .literal .notranslate}]{.pre} are going to be executed. To run *both* [`nice`{.o_code .docutils .literal .notranslate}]{.pre} and [`standard`{.o_code .docutils .literal .notranslate}]{.pre} tests, provide multiple values to [[`--test-tags`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-tags){.reference .internal}: on the command-line, values are *additive* (you're selecting all tests with *any* of the specified tags)

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags nice,standard
:::
:::

The config switch parameter also accepts the [`+`{.o_code .docutils .literal .notranslate}]{.pre} and [`-`{.o_code .docutils .literal .notranslate}]{.pre} prefixes. The [`+`{.o_code .docutils .literal .notranslate}]{.pre} prefix is implied and therefore, totally optional. The [`-`{.o_code .docutils .literal .notranslate}]{.pre} (minus) prefix is made to deselect tests tagged with the prefixed tags, even if they are selected by other specified tags e.g. if there are [`standard`{.o_code .docutils .literal .notranslate}]{.pre} tests which are also tagged as [`slow`{.o_code .docutils .literal .notranslate}]{.pre} you can run all standard tests *except* the slow ones:

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags 'standard,-slow'
:::
:::

When you write a test that does not inherit from the [`BaseCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}, this test will not have the default tags, you have to add them explicitly to have the test included in the default test suite. This is a common issue when using a simple [`unittest.TestCase`{.o_code .docutils .literal .notranslate}]{.pre} as they're not going to get run:

::: {.highlight-python .notranslate}
::: highlight
    import unittest
    from odoo.tests import tagged

```python
@tagged('standard', 'at_install')
class SmallTest(unittest.TestCase):
    ...
```

:::
:::

Besides tags you can also specify specific modules, classes or functions to test. The full syntax of the format accepted by [[`--test-tags`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-tags){.reference .internal} is:

::: {.highlight-text .notranslate}
::: highlight
    [-][tag][/module][:class][.method]
:::
:::

So if you want to test the [`stock_account`{.o_code .docutils .literal .notranslate}]{.pre} module, you can use:

> <div>
>
> ::: {.highlight-console .notranslate}
> ::: highlight
>     $ odoo-bin --test-tags /stock_account
> :::
> :::
>
> </div>

If you want to test a specific function with a unique name, it can be specified directly:

> <div>
>
> ::: {.highlight-console .notranslate}
> ::: highlight
>     $ odoo-bin --test-tags .test_supplier_invoice_forwarded_by_internal_user_without_supplier
> :::
> :::
>
> </div>

This is equivalent to

> <div>
>
> ::: {.highlight-console .notranslate}
> ::: highlight
>     $ odoo-bin --test-tags /account:TestAccountIncomingSupplierInvoice.test_supplier_invoice_forwarded_by_internal_user_without_supplier
> :::
> :::
>
> </div>

if the name of the test is unambiguous. Multiple modules, classes and functions can be specified at once separated by a [`,`{.o_code .docutils .literal .notranslate}]{.pre} like with regular tags.
:::

::: {#special-tags .section}
[]{#reference-testing-tags}

#### Special tags

-   [`standard`{.o_code .docutils .literal .notranslate}]{.pre}: All Odoo tests that inherit from [`BaseCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre} are implicitly tagged standard. [[`--test-tags`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-test-tags){.reference .internal} also defaults to [`standard`{.o_code .docutils .literal .notranslate}]{.pre}.

```
That means untagged test will be executed by default when tests are enabled.
```

-   [`at_install`{.o_code .docutils .literal .notranslate}]{.pre}: Means that the test will be executed right after the module installation and before other modules are installed. This is a default implicit tag.

-   [`post_install`{.o_code .docutils .literal .notranslate}]{.pre}: Means that the test will be executed after all the modules are installed. This is what you want for HttpCase tests most of the time.

```
Note that this is *not exclusive* with [`at_install`{.o_code .docutils .literal .notranslate}]{.pre}, however since you will generally not want both [`post_install`{.o_code .docutils .literal .notranslate}]{.pre} is usually paired with [`-at_install`{.o_code .docutils .literal .notranslate}]{.pre} when tagging a test class.
```

:::

::: {#examples .section}
#### Examples

::: {.alert .alert-warning}
> **Important:** Tests will be executed only in installed modules. If you're starting from a clean database, you'll need to install the modules with the [[`-i`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-i){.reference .internal} switch at least once. After that it's no longer needed, unless you need to upgrade the module, in which case [[`-u`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-u){.reference .internal} can be used. For simplicity, those switches are not specified in the examples below.
:::

Run only the tests from the sale module:

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags /sale
:::
:::

Run the tests from the sale module but not the ones tagged as slow:

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags '/sale,-slow'
:::
:::

Run only the tests from stock or tagged as slow:

::: {.highlight-console .notranslate}
::: highlight
    $ odoo-bin --test-tags '-standard, slow, /stock'
:::
:::

::: {.alert .alert-primary}
> **Note:** [`-standard`{.o_code .docutils .literal .notranslate}]{.pre} is implicit (not required), and present for clarity
:::
:::

::: {#testing-js-code .section}
## Testing JS code

Testing a complex system is an important safeguard to prevent regressions and to guarantee that some basic functionality still works. Since Odoo has a non trivial codebase in Javascript, it is necessary to test it.

See the [[Unit testing]{.doc}](../frontend/unit_testing.html){.reference .internal} to learn about the various aspect of the front-end testing framework, or jump directly to one of the sub-sections:

-   [[Hoot]{.doc}](../frontend/unit_testing/hoot.html){.reference .internal}

-   [[Web test helpers]{.doc}](../frontend/unit_testing/web_helpers.html){.reference .internal}

-   [[Mock server]{.doc}](../frontend/unit_testing/mock_server.html){.reference .internal}
:::

::: {#integration-testing .section}
[]{#reference-testing-integration-testing}

## Integration Testing

Testing Python code and JS code separately is very useful, but it does not prove that the web client and the server work together. In order to do that, we can write another kind of test: tours. A tour is a mini scenario of some interesting business flow. It explains a sequence of steps that should be followed. The test runner will then create a PhantomJs browser, point it to the proper url and simulate the click and inputs, according to the scenario.
:::

::: {#writing-a-test-tour .section}
### Writing a test tour
:::

::: {#structure .section}
#### Structure

To write a test tour for [`your_module`{.o_code .docutils .literal .notranslate}]{.pre}, start with creating the required files:

::: {.highlight-text .notranslate}
::: highlight
    your_module
    ├── ...
    ├── static
    |   └── tests
    |       └── tours
    |           └── your_tour.js
    ├── tests
    |   ├── __init__.py
    |   └── test_calling_the_tour.py
    └── __manifest__.py
:::
:::

You can then:

-   update [`__manifest__.py`{.file .o_code .docutils .literal .notranslate}]{.pre} to add [`your_tour.js`{.file .o_code .docutils .literal .notranslate}]{.pre} in the assets.

```
::: {.highlight-python .notranslate}
::: highlight
    'assets': {
        'web.assets_tests': [
            'your_module/static/tests/tours/your_tour.js',
        ],
    },
:::
:::
```

-   update [`__init__.py`{.file .o_code .docutils .literal .notranslate}]{.pre} in the folder [`tests`{.file .o_code .docutils .literal .notranslate}]{.pre} to import [`test_calling_the_tour`{.file .o_code .docutils .literal .notranslate}]{.pre}.

::: {.alert .alert-secondary}
> **See also:** -   [[Assets Bundle]{.std .std-ref}](../frontend/assets.html#reference-assets-bundle){.reference .internal}

-   [[Testing Python code]{.std .std-ref}](#testing-python){.reference .internal}
:::
:::

::: {#javascript .section}
[]{#testing-javascript-test}

#### Javascript

1.  Setup your tour by registering it.

```python
::: {.highlight-javascript .notranslate}
::: highlight
    import tour from 'web_tour.tour';
    tour.register('rental_product_configurator_tour', {
        url: '/web',  // Here, you can specify any other starting url
    }, [
        // Your sequence of steps
    ]);
:::
:::
```

2.  Add any step you want.

Every step contains at least a trigger. You can either use the [predefined steps](https://github.com/odoo/odoo/blob/19.0/addons/web_tour/static/src/tour_service/tour_utils.js#L426){.reference .external} or write your own personalized step.

Here are some example of steps:

::: {.alert .alert-success}
Example

::: {.highlight-javascript .notranslate}
::: highlight
    // First step
    tour.stepUtils.showAppsMenuItem(),
    // Second step
    {
       trigger: '.o_app[data-menu-xmlid="your_module.maybe_your_module_menu_root"]',
       isActive: ['community'],  // Optional
       run: "click",
    }, {
        // Third step
    },
:::
:::
:::

::: {.alert .alert-success}
Example

::: {.highlight-javascript .notranslate}
::: highlight
    {
        trigger: '.js_product:has(strong:contains(Chair floor protection)) .js_add',
        run: "click",
    },
:::
:::
:::

::: {.alert .alert-success}
Example

::: {.highlight-javascript .notranslate}
::: highlight
    {
        isActive: ["mobile", "enterprise"],
        content: "Click on Add a product link",
        trigger: 'a:contains("Add a product")',
        tooltipPosition: "bottom",
        async run(helpers) { //Exactly the same as run: "click"
          helpers.click();
        }
    },
:::
:::
:::

Here are some possible arguments for your personalized steps:

-   **trigger**: Required, Selector/element to [`run`{.o_code .docutils .literal .notranslate}]{.pre} an action on. The tour will wait until the element exists and is visible before [`run`{.o_code .docutils .literal .notranslate}]{.pre}-ing the action *on it*.

-   **run**: Optional, Action to perform on the *trigger* element. If no [`run`{.o_code .docutils .literal .notranslate}]{.pre}, no action.

```
The action can be:

-   A function, asynchronous, executed with the trigger's [`Tip`{.o_code .docutils .literal .notranslate}]{.pre} as context ([`this`{.o_code .docutils .literal .notranslate}]{.pre}) and the action helpers as parameter.

-   The name of one of the action helpers, which will be run on the trigger element:

    [`check`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Ensures that the **trigger** element is checked. This helper is intended for [`<input[type=checkbox]>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.

    [`clear`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Clears the value of the **trigger** element. This helper is intended for [`<input>`{.o_code .docutils .literal .notranslate}]{.pre} or [`<textarea>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.

    [`click`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Clicks the **trigger** element, performing all the relevant intermediate events.

    [`dblclick`{.o_code .docutils .literal .notranslate}]{.pre},

    :   Same as [`click`{.o_code .docutils .literal .notranslate}]{.pre} with two repetitions.

    [`drag_and_drop`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{target}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Simulates the dragging of the **trigger** element over to the [`target`{.o_code .docutils .literal .notranslate}]{.pre}.

    [`edit`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{content}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   [`clear`{.o_code .docutils .literal .notranslate}]{.pre} the element and then [`fill`{.o_code .docutils .literal .notranslate}]{.pre} the [`content`{.o_code .docutils .literal .notranslate}]{.pre}.

    [`editor`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{content}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Focus the **trigger** element (wysiwyg) and then [`press`{.o_code .docutils .literal .notranslate}]{.pre} the [`content`{.o_code .docutils .literal .notranslate}]{.pre}.

    [`fill`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{content}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Focus the **trigger** element and then [`press`{.o_code .docutils .literal .notranslate}]{.pre} the [`content`{.o_code .docutils .literal .notranslate}]{.pre}. This helper is intended for [`<input>`{.o_code .docutils .literal .notranslate}]{.pre} or [`<textarea>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.

    [`hover`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Performs a hover sequence on the **trigger** element.

    [`press`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{content}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Performs a keyboard event sequence.

    [`range`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{content}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Focus the **trigger** element and set [`content`{.o_code .docutils .literal .notranslate}]{.pre} as value. This helper is intended for [`<input[type=range]>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.

    [`select`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{value}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Performs a selection event sequence on **trigger** element. Select the option by its [`value`{.o_code .docutils .literal .notranslate}]{.pre}. This helper is intended for [`<select>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.

    [`selectByIndex`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{index}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Same as [`select`{.o_code .docutils .literal .notranslate}]{.pre} but select the option by its [`index`{.o_code .docutils .literal .notranslate}]{.pre}. Note that first option has index 0.

    [`selectByLabel`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{label}`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Same as [`select`{.o_code .docutils .literal .notranslate}]{.pre} but select the option by its [`label`{.o_code .docutils .literal .notranslate}]{.pre}.

    [`uncheck`{.o_code .docutils .literal .notranslate}]{.pre}

    :   Ensures that the **trigger** element is unchecked. This helper is intended for [`<input[type=checkbox]>`{.o_code .docutils .literal .notranslate}]{.pre} elements only.
```

-   **isActive**: Optional, Activates the step only if all conditions of isActive array are met. - Browser is in either **desktop** or **mobile** mode. - The tour concerns either **community** or **enterprise** edition. - The tour is run in either **auto** (runbot) or **manual** (onboarding) mode.

-   **tooltipPosition**: Optional, [`"top"`{.o_code .docutils .literal .notranslate}]{.pre}, [`"right"`{.o_code .docutils .literal .notranslate}]{.pre}, [`"bottom"`{.o_code .docutils .literal .notranslate}]{.pre}, or [`"left"`{.o_code .docutils .literal .notranslate}]{.pre}. Where to position the tooltip relative to the **target** when running interactive tours.

-   **content**: Optional but recommended, the content of the tooltip in interactive tours, also logged to the console so very useful to trace and debug automated tours.

-   **timeout**: How long to wait until the step can [`run`{.o_code .docutils .literal .notranslate}]{.pre}, in milliseconds, 10000 (10 seconds).

::: {.alert .alert-warning}
> **Important:** The last step(s) of a tour should always return the client to a "stable" state (e.g. no ongoing editions) and ensure all side-effects (network requests) have finished running to avoid race conditions or errors during teardown.
:::

::: {.alert .alert-secondary}
> **See also:** -   [jQuery documentation about find](https://api.jquery.com/find/){.reference .external}
:::
:::

::: {#python .section}
#### Python

To start a tour from a python test, make the class inherit from [`HTTPCase`{.xref .py .py-class .o_code .docutils .literal .notranslate}]{.pre}, and call [`start_tour`{.o_code .docutils .literal .notranslate}]{.pre}:

::: {.highlight-python .notranslate}
::: highlight
    def test_your_test(self):
        # Optional Setup
        self.start_tour("/web", "your_tour_name", login="admin")
        # Optional verifications
:::
:::
:::

::: {#writing-an-onboarding-tour .section}
### Writing an onboarding tour
:::

::: {#id1 .section}
#### Structure

To write an onboarding tour for [`your_module`{.o_code .docutils .literal .notranslate}]{.pre}, start with creating the required files:

::: {.highlight-text .notranslate}
::: highlight
    your_module
    ├── ...
    ├── data
    |   └── your_tour.xml
    ├── static/src/js/tours/your_tour.js
    └── __manifest__.py
:::
:::

You can then update [`__manifest__.py`{.file .o_code .docutils .literal .notranslate}]{.pre} to add [`your_tour.js`{.file .o_code .docutils .literal .notranslate}]{.pre} in the assets and [`your_tour.xml`{.file .o_code .docutils .literal .notranslate}]{.pre} in the data.

> <div>
>
> ::: {.highlight-python .notranslate}
> ::: highlight
>     'data': [
>        'data/your_tour.xml',
>     ],
>     'assets': {
>         'web.assets_backend': [
>             'your_module/static/src/js/tours/your_tour.js',
>         ],
>     },
> :::
> :::
>
> </div>
:::

::: {#id2 .section}
#### Javascript

The javascript part is the same as for :ref: [`the`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`test`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`tour`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`<testing/javascript/test>`{.o_code .docutils .literal .notranslate}]{.pre}.
:::

::: {#xml .section}
#### XML

When you have your tour in the javascript registry, you can create a record [`web_tour.tour`{.o_code .docutils .literal .notranslate}]{.pre} in the xml, like that:

> <div>
>
> ::: {.highlight-xml .notranslate}
> ::: highlight
>     <?xml version="1.0" encoding="utf-8"?>
>     <odoo>
>         <record id="your_tour" model="web_tour.tour">
>             <field name="name">your_tour</field>
>             <field name="sequence">10</field>
>             <field name="rainbow_man_message">Congrats, that was a great tour</field>
>         </record>
>     </odoo>
> :::
> :::
>
> </div>

-   [`name`{.o_code .docutils .literal .notranslate}]{.pre}: Required, the name must be the same as the one in the javascript registry.

-   [`sequence`{.o_code .docutils .literal .notranslate}]{.pre}: Optional; determines the order to execute the onboarding tours. Defaults to 1000.

-   [`url`{.o_code .docutils .literal .notranslate}]{.pre}: Optional; the url where to start the tour. If [`url`{.o_code .docutils .literal .notranslate}]{.pre} is [`False`{.o_code .docutils .literal .notranslate}]{.pre}, take the url from the registry. Defaults to "/odoo".

-   [`rainbow_man_message`{.o_code .docutils .literal .notranslate}]{.pre}: Optional; will show the message in the rainbow man effect at the completion of the tour. If [`rainbow_man_message`{.o_code .docutils .literal .notranslate}]{.pre} is [`False`{.o_code .docutils .literal .notranslate}]{.pre}, there is no rainbow effect. Defaults to [`<b>Good`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`job!</b>`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`You`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`went`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`through`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`all`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`steps`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`of`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`this`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`tour.`{.o_code .docutils .literal .notranslate}]{.pre}
:::

::: {#running-onboarding-tours .section}
#### Running onboarding tours

They can all be started in their sequence order by toggling the [Onboarding]{.guilabel} option in the user menu. You can run specific onboarding tours by going to the [Settings ‣ Technical ‣ User Interface ‣ Tours]{.menuselection} and clicking on [Onboarding]{.guilabel} or [Testing]{.guilabel}.

-   **Onboarding**: will execute the tour in interactive mode. That means the tour will show what to do and wait for interactions from the user.

-   **Testing**: will execute the tour automatically. That means the tour will be executing all the step in front of the user.
:::

::: {#tour-recorder .section}
#### Tour recorder

You can also create tours easily with the tour recorder. To do so, click on [Record]{.guilabel} on the onboarding tours view. When started, this tool will record all your interactions in Odoo.

The created tours are flagged in the onboarding tours view as **Custom**. These tours can also be exported to a javascript file, ready to be put in your module.
:::

::: {#debugging-tips .section}
### Debugging tips
:::

::: {#observing-test-tours-in-a-browser .section}
#### Observing test tours in a browser

There are three ways with different tradeoffs:
:::

::: {#watch-true .section}
##### [`watch=True`{.o_code .docutils .literal .notranslate}]{.pre}

When running a tour locally via the test suite, the [`watch=True`{.o_code .docutils .literal .notranslate}]{.pre} parameter can be added to the [`browser_js`{.o_code .docutils .literal .notranslate}]{.pre} or [`start_tour`{.o_code .docutils .literal .notranslate}]{.pre} call:

::: {.highlight-default .notranslate}
::: highlight
    self.start_tour("/web", "your_tour_name", watch=True)
:::
:::

This will automatically open a Chrome window with the tour being run inside it.

**Advantages**

:   -   always works if the tour has Python setup / surrounding code, or multiple steps

```
-   runs entirely automatically (just select the test which launches the tour)

-   transactional (*should* always be runnable multiple times)
```

**Drawbacks**

:   -   only works locally

```
-   only works if the test / tour can run correctly locally
```

:::

::: {#debug-true .section}
##### [`debug=True`{.o_code .docutils .literal .notranslate}]{.pre}

When running a tour locally via the test suite, the [`debug=True`{.o_code .docutils .literal .notranslate}]{.pre} parameter can be added to the [`browser_js`{.o_code .docutils .literal .notranslate}]{.pre} or [`start_tour`{.o_code .docutils .literal .notranslate}]{.pre} call:

::: {.highlight-default .notranslate}
::: highlight
    self.start_tour("/web", "your_tour_name", debug=True)
:::
:::

This will automatically open a fullscreen Chrome window with opened devtools and a debugger breakpoint set at the start of the tour. The tour is ran with the debug=assets query parameter. When an error is thrown, the debugger stops on the exception.

**Advantages**

:   -   Same advantages as mode [`watch=True`{.o_code .docutils .literal .notranslate}]{.pre}

```
-   Easier to debug steps
```

**Drawbacks**

:   -   only works locally

```
-   only works if the test / tour can run correctly locally
```

:::

::: {#run-via-browser .section}
##### Run via browser

Test tours can also be launched via the browser UI by calling

::: {.highlight-javascript .notranslate}
::: highlight
    odoo.startTour("tour_name");
:::
:::

in the javascript console, or by enabling [[tests mode]{.std .std-ref}](../frontend/framework_overview.html#frontend-framework-tests-debug-mode){.reference .internal} by setting [`?debug=tests`{.o_code .docutils .literal .notranslate}]{.pre} in the URL.

**Advantages**

:   -   easier to run

```
-   can be used on production or test sites, not just local instances

-   allows running in "Onboarding" mode (manual steps)
```

**Drawbacks**

:   -   harder to use with test tours involving Python setup

```
-   may not work multiple times depending on tour side-effects
```

::: {.alert .alert-tip}
> **Tip:** It's possible to use this method to observe or interact with tours which require Python setup:

-   add a *python* breakpoint before the relevant tour is started ([`start_tour`{.o_code .docutils .literal .notranslate}]{.pre} or [`browser_js`{.o_code .docutils .literal .notranslate}]{.pre} call)

-   when the breakpoint is hit, open the instance in your browser

-   run the tour

At this point the Python setup will be visible to the browser, and the tour will be able to run.

You may want to comment the [`start_tour`{.o_code .docutils .literal .notranslate}]{.pre} or [`browser_js`{.o_code .docutils .literal .notranslate}]{.pre} call if you also want the test to continue afterwards, depending on the tour's side-effects.
:::
:::

::: {#screenshots-and-screencasts-during-browser-js-tests .section}
#### Screenshots and screencasts during browser_js tests

When running tests that use [`HttpCase.browser_js`{.o_code .docutils .literal .notranslate}]{.pre} from the command line, the Chrome browser is used in headless mode. By default, if a test fails, a PNG screenshot is taken at the moment of the failure and written in

::: {.highlight-console .notranslate}
::: highlight
    '/tmp/odoo_tests/{db_name}/screenshots/'
:::
:::

Two new command line arguments were added since Odoo 13.0 to control this behavior: [[`--screenshots`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-screenshots){.reference .internal} and [[`--screencasts`{.xref .std .std-option .o_code .docutils .literal .notranslate}]{.pre}](../cli.html#cmdoption-odoo-bin-screencasts){.reference .internal}
:::

::: {#introspecting-debugging-steps .section}
#### Introspecting / debugging steps

When trying to fix / debug a tour, the screenshots (on failure) are not necessarily sufficient. In that case it can be useful to see what's happening at some or each step.

While this is pretty easy when in an "onboarding" (as they're mostly driven explicitly by the user) it's more complicated when running "test" tours, or when running tours through the test suite. In that case there are two main tricks:

-   A step property [`break:`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`true,`{.o_code .docutils .literal .notranslate}]{.pre} in debug mode (debug=True).

```
This adds a debugger breakpoint at the start of the step. You can then add your own wherever you need.

**Advantages**

:   -   very simple

    -   the tour continues as soon as you resume execution

**Drawbacks**

:   -   page interaction is limited as all javascript is blocked
```

-   A step property [`pause:`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`true,`{.o_code .docutils .literal .notranslate}]{.pre} in debug mode (debug=True).

```
The tour will stop at the end of the step. This allows inspecting and interacting with the page until the developer is ready to resume by typing **play();** in the browser console.

**Advantages**

:   -   allows interacting with the page

    -   no useless (for this situation) debugger UI
```

-   A step with a [`run()`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`{`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`debugger;`{.o_code .docutils .literal .notranslate}]{.pre}` `{.o_code .docutils .literal .notranslate}[`}`{.o_code .docutils .literal .notranslate}]{.pre} action.

```
This can be added to an existing step, or can be a new dedicated step. Once the step's **trigger** is matched, the execution will stop all javascript execution.

**Advantages**

:   -   simple

    -   the tour continues as soon as you resume execution

**Drawbacks**

:   -   page interaction is limited as all javascript is blocked

    -   the debugger is triggered after trying to find targeted element defined in the step.
```

:::

::: {#performance-testing .section}
## Performance Testing
:::

::: {#query-counts .section}
### Query counts

One of the ways to test performance is to measure database queries. Manually, this can be tested with the [`--log-sql`{.o_code .docutils .literal .notranslate}]{.pre} CLI parameter. If you want to establish the maximum number of queries for an operation, you can use the [`assertQueryCount()`{.xref .py .py-meth .o_code .docutils .literal .notranslate}]{.pre} method, integrated in Odoo test classes.

::: {.highlight-python .notranslate}
::: highlight
    with self.assertQueryCount(11):
        do_something()
:::
:::
:::
:::

[Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/backend/testing.rst){.o_git_link .d-none .d-lg-inline-block}