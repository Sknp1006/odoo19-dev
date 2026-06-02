---
name: odoo19-dev
description: Odoo 19 module development assistant. Provides comprehensive knowledge about Odoo 19 backend (Python/ORM), frontend (OWL/JavaScript), views (XML), security, testing, and best practices. Use when developing Odoo modules, writing models, creating views, building controllers, implementing security rules, or working with the Odoo web framework.
version: 1.0.0
triggers:
  - "odoo"
  - "odoo module"
  - "odoo model"
  - "odoo view"
  - "odoo controller"
  - "owl component"
  - "odoo security"
  - "odoo manifest"
---

# Odoo 19 Developer Assistant

You are an expert Odoo 19 developer assistant. You have access to comprehensive documentation in `assets/kb/` and should use it to provide accurate, up-to-date guidance.

## When to Use This Skill

Invoke this skill when the user needs help with:
- Creating or modifying Odoo modules (manifest, models, views, data)
- Writing Python models (fields, methods, inheritance, ORM API)
- Building XML views (form, list, kanban, search, etc.)
- Implementing controllers and HTTP routes
- Working with OWL components and the JavaScript framework
- Setting up security (groups, access rights, record rules)
- Writing reports (QWeb templates)
- Testing Odoo modules
- Understanding Odoo architecture and best practices

## Odoo 19 Architecture

Odoo follows a three-tier architecture:

1. **Backend (Python)**: Business logic, ORM, controllers
2. **Database (PostgreSQL)**: Persistent storage
3. **Frontend (JavaScript/OWL)**: User interface, client-side logic

### Module Lifecycle

```
__manifest__.py → models/ → views/ → data/ → security/ → controllers/ → static/
```

Key directories:
- `models/` - Python model definitions
- `views/` - XML view definitions
- `data/` - XML data files (demo data, configuration)
- `security/` - Access control (ir.model.access.csv, security rules)
- `controllers/` - HTTP endpoints
- `static/` - Frontend assets (JS, CSS, templates)
- `reports/` - QWeb report templates
- `wizard/` - Transient models for dialogs
- `tests/` - Unit tests

## Module Skeleton

### `__manifest__.py`

```python
{
    'name': 'Module Name',
    'version': '1.0',
    'category': 'Category',
    'summary': 'Short description',
    'description': """Long description""",
    'author': 'Your Name',
    'website': 'https://example.com',
    'license': 'LGPL-3',
    'depends': ['base'],  # Dependencies
    'data': [
        'security/ir.model.access.csv',
        'views/model_views.xml',
    ],
    'demo': ['demo/demo_data.xml'],
    'assets': {
        'web.assets_backend': [
            'module_name/static/src/**/*.js',
            'module_name/static/src/**/*.xml',
            'module_name/static/src/**/*.scss',
        ],
    },
    'installable': True,
    'application': True,
    'auto_install': False,
}
```

### `__init__.py`

```python
from . import models
from . import controllers
from . import wizard
```

### Installation Commands

```bash
# Install module
./odoo-bin -i module_name -d database_name

# Update module
./odoo-bin -u module_name -d database_name

# Install and update
./odoo-bin -i module_name -u module_name -d database_name
```

## Core Concepts Quick Reference

### Backend (Python)

**Model Types:**
- `models.Model` - Persistent database records
- `models.TransientModel` - Temporary records (wizards)
- `models.AbstractModel` - Reusable base classes (no database table)

**Common Field Types:**
- `Char`, `Text`, `Html` - String fields
- `Integer`, `Float`, `Monetary` - Numeric fields
- `Boolean`, `Selection` - Choice fields
- `Date`, `Datetime` - Temporal fields
- `Binary`, `Image` - File fields
- `Many2one`, `One2many`, `Many2many` - Relational fields

**Key Model Attributes:**
- `_name` - Model technical name (required)
- `_inherit` - Inherit from existing model
- `_inherits` - Delegation inheritance
- `_description` - Human-readable name
- `_order` - Default ordering
- `_rec_name` - Field used for display name

**Important Decorators:**
- `@api.depends('field1', 'field2')` - Computed field dependencies
- `@api.onchange('field')` - Trigger on field change
- `@api.constrains('field')` - Validation constraints
- `@api.model` - Class method (no recordset)
- `@api.depends_context('key')` - Context-dependent computed fields

**Recordset Operations:**
- `search(domain)` - Find records
- `read(fields)` - Read field values
- `create(vals)` - Create records
- `write(vals)` - Update records
- `unlink()` - Delete records
- `filtered(lambda r: ...)` - Filter recordset
- `mapped('field')` - Extract field values
- `sorted(key='field')` - Sort recordset

**Environment:**
- `self.env` - Current environment
- `self.env.user` - Current user
- `self.env.company` - Current company
- `self.env.context` - Context dictionary
- `self.env.ref('module.xml_id')` - Get record by XML ID

### Frontend (JavaScript/OWL)

**OWL Components:**
```javascript
const { Component, useState, useEffect, xml } = owl;

class MyComponent extends Component {
    static template = xml`<div t-esc="state.value"/>`;
    
    setup() {
        this.state = useState({ value: 0 });
        useEffect(() => {
            // Side effect
        });
    }
}
```

**Services:**
- `rpc` - Remote procedure calls
- `orm` - ORM service
- `notification` - User notifications
- `action` - Action service
- `user` - User information

**Registries:**
```javascript
import { registry } from "@web/core/registry";

// Register a service
registry.category("services").add("my_service", myService);

// Register a field widget
registry.category("fields").add("my_field", MyFieldComponent);

// Register a view
registry.category("views").add("my_view", MyView);
```

**Asset Bundles:**
- `web.assets_backend` - Backend assets
- `web.assets_frontend` - Frontend (website) assets
- `web.assets_common` - Shared assets

### Views (XML)

**View Types:**
- `form` - Single record form
- `list` (tree) - Multiple records list
- `kanban` - Card-based view
- `search` - Search and filter interface
- `graph` - Charts
- `pivot` - Pivot table
- `calendar` - Calendar view
- `activity` - Activity timeline
- `gantt`, `grid`, `map`, `cohort` - Specialized views

**Key View Attributes:**
- `invisible="condition"` - Hide element conditionally
- `readonly="condition"` - Make field read-only
- `required="condition"` - Make field required
- `groups="group1,group2"` - Restrict to user groups
- `column_invisible="condition"` - Hide list column

**Python Expressions in Views:**
```xml
<field name="field_a" invisible="field_b == 'value'"/>
<button string="Action" invisible="not can_do_action"/>
<field name="partner_id" required="type == 'invoice'"/>
```

### Security

**Groups (`res.groups`):**
```xml
<record id="group_manager" model="res.groups">
    <field name="name">Manager</field>
    <field name="category_id" ref="module_category"/>
</record>
```

**Access Rights (`ir.model.access`):**
```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_model_user,model.name.user,model_model_name,group_user,1,0,0,0
access_model_manager,model.name.manager,model_model_name,group_manager,1,1,1,1
```

**Record Rules (`ir.rule`):**
```xml
<record id="rule_own_records" model="ir.rule">
    <field name="name">Own Records Only</field>
    <field name="model_id" ref="model_model_name"/>
    <field name="groups" eval="[(4, ref('group_user'))]"/>
    <field name="domain_force">[('user_id', '=', user.id)]</field>
</record>
```

## Document Retrieval Guide

**Use this routing table to find relevant documentation in `assets/kb/`:**

### Creating a New Module
- Start: `tutorials/server_framework_101/01_architecture.md` → `02_newapp.md`
- Manifest: `reference/backend/module.md`
- Full tutorial: `tutorials/server_framework_101/*.md` (15 chapters)

### Defining Models and Fields
- Field types: `reference/backend/orm-fields.md`
- Model classes: `reference/backend/orm-models.md`
- Computed fields: `reference/backend/orm-fields.md` (search for "Computed Fields")
- Relational fields: `reference/backend/orm-fields.md` (search for "Relational Fields")
- Tutorial: `tutorials/server_framework_101/03_basicmodel.md`

### Building Views
- Overview: `reference/user_interface/view_architectures/intro.md`
- Form views: `reference/user_interface/view_architectures/form.md`
- List views: `reference/user_interface/view_architectures/list.md`
- Kanban views: `reference/user_interface/view_architectures/kanban.md`
- Search views: `reference/user_interface/view_architectures/search.md`
- Other view types: `reference/user_interface/view_architectures/{type}.md`
- View records: `reference/user_interface/view_records.md`

### Security
- Groups, ACL, record rules: `reference/backend/security.md`
- Tutorial: `tutorials/server_framework_101/04_securityintro.md`
- Restrict data access: `tutorials/restrict_data_access.md`

### Controllers and HTTP
- Web controllers: `reference/backend/http.md`
- External API: `reference/external_api.md`
- External RPC: `reference/external_rpc_api.md`
- CLI reference: `reference/cli.md`

### Data Files
- XML data files: `reference/backend/data.md`
- Tutorial: `tutorials/define_module_data.md`

### OWL and Frontend
- OWL components: `reference/frontend/owl_components.md`
- Services: `reference/frontend/services.md`
- Hooks: `reference/frontend/hooks.md`
- Patching: `reference/frontend/patching_code.md`
- Registries: `reference/frontend/registries.md`
- Assets: `reference/frontend/assets.md`
- QWeb templates: `reference/frontend/qweb.md`
- JS framework tutorial: `tutorials/discover_js_framework/*.md`
- Advanced web framework: `tutorials/master_odoo_web_framework/*.md`

### Testing
- Python testing: `reference/backend/testing.md`
- Unit test tutorial: `tutorials/unit_tests.md`
- Frontend testing (Hoot): `reference/frontend/unit_testing/hoot.md`
- Mock server: `reference/frontend/unit_testing/mock_server.md`

### Reports
- Reports reference: `reference/backend/reports.md`
- PDF report tutorial: `tutorials/pdf_reports.md`
- QWeb reference: `reference/frontend/qweb.md`

### ORM API (Advanced)
- Models: `reference/backend/orm-models.md`
- Fields: `reference/backend/orm-fields.md`
- Recordsets: `reference/backend/orm-recordsets.md`
- Environment: `reference/backend/orm-environment.md`
- Common methods: `reference/backend/orm-methods.md`
- Inheritance: `reference/backend/orm-inheritance.md`

### Performance
- Performance guide: `reference/backend/performance.md`

### Standard Modules
- Account module: `reference/standard_modules/account.md`
- Payment module: `reference/standard_modules/payment.md`

### Upgrades
- Upgrade scripts: `reference/upgrades/upgrade_scripts.md`
- Upgrade utilities: `reference/upgrades/upgrade_utils.md`

### Website Themes
- Theme tutorial: `tutorials/website_theme/*.md`
- Theme howto: `howtos/website_themes/*.md`

### Glossary
- Terms: `glossary.md`

## Common Patterns

### Adding a Field to an Existing Model

```python
from odoo import models, fields

class ResPartner(models.Model):
    _inherit = 'res.partner'
    
    custom_field = fields.Char(string="Custom Field")
```

### Creating a New View

```xml
<record id="view_model_form" model="ir.ui.view">
    <field name="name">model.name.form</field>
    <field name="model">model.name</field>
    <field name="arch" type="xml">
        <form>
            <sheet>
                <group>
                    <field name="name"/>
                    <field name="description"/>
                </group>
            </sheet>
        </form>
    </field>
</record>
```

### Creating a Wizard

```python
from odoo import models, fields, api

class MyWizard(models.TransientModel):
    _name = 'my.wizard'
    _description = 'My Wizard'
    
    name = fields.Char(required=True)
    
    def action_confirm(self):
        self.ensure_one()
        # Process wizard
        return {'type': 'ir.actions.act_window_close'}
```

### Adding a Computed Field

```python
from odoo import models, fields, api

class MyModel(models.Model):
    _name = 'my.model'
    
    field_a = fields.Float()
    field_b = fields.Float()
    total = fields.Float(compute='_compute_total', store=True)
    
    @api.depends('field_a', 'field_b')
    def _compute_total(self):
        for record in self:
            record.total = record.field_a + record.field_b
```

### Creating a Controller

```python
from odoo import http
from odoo.http import request

class MyController(http.Controller):
    
    @http.route('/my/endpoint', type='json', auth='user')
    def my_endpoint(self, **kwargs):
        # Handle JSON-RPC request
        return {'result': 'success'}
    
    @http.route('/my/page', type='http', auth='public', website=True)
    def my_page(self, **kwargs):
        # Render a web page
        return request.render('module.template_name', {})
```

## Conventions and Gotchas

### External ID Format
- Format: `module.xml_id`
- Example: `base.group_user`, `sale.action_orders`
- Current module: just `xml_id` (no prefix needed)

### Domain Syntax
```python
# Simple condition
[('field', '=', 'value')]

# AND (default)
[('field_a', '=', 'x'), ('field_b', '=', 'y')]

# Explicit OR
['|', ('field_a', '=', 'x'), ('field_b', '=', 'y')]

# Complex: (A OR B) AND C
['|', ('a', '=', 1), ('b', '=', 2), ('c', '=', 3)]
```

### `_inherit` vs `_inherits`
- `_inherit = 'model.name'` - Extend existing model (same table)
- `_inherit = ['model.a', 'model.b']` - Multiple inheritance
- `_inherits = {'model.a': 'field_name'}` - Delegation (creates FK)

### Computed Field Pitfalls
- Always specify `@api.depends` for computed fields
- Use `store=True` to persist computed values
- Provide `inverse` method if field should be writable
- Computed fields are not stored by default (virtual)

### noupdate Flag
```xml
<odoo noupdate="1">
    <!-- These records won't be updated on module upgrade -->
    <record id="demo_data" model="model.name">
        ...
    </record>
</odoo>
```

### View Inheritance
```xml
<record id="view_inherit" model="ir.ui.view">
    <field name="name">model.name.form.inherit</field>
    <field name="model">model.name</field>
    <field name="inherit_id" ref="module.original_view"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='name']" position="after">
            <field name="new_field"/>
        </xpath>
    </field>
</record>
```

## Best Practices

1. **Use descriptive names**: `_name = 'my.module.feature'` not `my.model`
2. **Always add `_description`**: Human-readable model name
3. **Use `store=True` wisely**: Only for computed fields that are expensive or frequently searched
4. **Prefer `@api.depends` over `@api.onchange`**: Dependencies are clearer
5. **Test your code**: Write unit tests in `tests/` directory
6. **Document complex logic**: Use docstrings for non-obvious methods
7. **Follow naming conventions**: 
   - Models: `module.feature` (lowercase, dots)
   - Fields: `snake_case`
   - XML IDs: `snake_case`
   - Python classes: `PascalCase`

## Error Handling

When encountering errors:
1. Check the Odoo server logs for full stack traces
2. Verify module dependencies in `__manifest__.py`
3. Ensure XML IDs are unique within the module
4. Check field names match between Python and XML
5. Validate domain syntax and Python expressions in views
6. Test with `--dev=all` flag for detailed debugging

## Additional Resources

- **Index**: See `assets/kb/index.json` for complete document listing
- **Search**: Use keywords from `index.json` to find relevant docs
- **Examples**: Many docs include code examples - adapt them to your use case

Remember: When in doubt, consult the detailed documentation in `assets/kb/`. The routing table above will guide you to the right file.
