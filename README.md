# Odoo 19 Developer Assistant Skill

An AI-powered Odoo 19 development assistant for [Qoder](https://qoder.ai). Provides comprehensive knowledge about Odoo 19 backend (Python/ORM), frontend (OWL/JavaScript), views (XML), security, testing, and best practices.

## Features

- **Module scaffolding** — manifest, models, views, data, security, controllers
- **Python models** — fields, methods, inheritance, ORM API, computed fields, constraints
- **XML views** — form, list, kanban, search, calendar, pivot, graph, and more
- **OWL & JavaScript** — components, services, hooks, registries, patching, QWeb templates
- **Security** — groups, access rights (ACL), record rules, domain filters
- **Reports** — QWeb PDF report templates
- **Testing** — Python unit tests (TransactionCase/HttpCase), frontend Hoot tests
- **Controllers** — HTTP routes, JSON-RPC endpoints, external API
- **Performance** — prefetch, read_group, optimization tips
- **Upgrades** — migration scripts and utilities

## Installation

### Personal (available across all your projects)

```bash
git clone https://github.com/sknp1006/odoo19-dev.git ~/.qoder-cn/skills/odoo19-dev
```

### Project-level (shared with anyone using the repository)

```bash
mkdir -p .qoder/skills
git clone https://github.com/sknp1006/odoo19-dev.git .qoder/skills/odoo19-dev
```

### Update

```bash
cd ~/.qoder-cn/skills/odoo19-dev && git pull
# or
cd .qoder/skills/odoo19-dev && git pull
```

## Usage

After installation, the skill is automatically available when you mention Odoo-related topics. Try:

```
"帮我创建一个 Odoo 模块"
"How do I define a computed field in Odoo 19?"
"帮我写一个 kanban 视图"
"How to set up record rules?"
"帮我给 res.partner 模型添加自定义字段"
"OWL 组件的 hooks 有哪些？"
```

## Project Structure

```
odoo19-dev/
├── SKILL.md              # Main skill instructions and quick reference
├── NOTICE                # Attribution and license notice
├── LICENSE               # CC BY-SA 4.0 full license text
├── CHANGELOG.md          # Version history
└── assets/kb/            # Odoo 19 knowledge base
    ├── index.json        # Document index with keywords
    ├── glossary.md       # Terminology glossary
    ├── reference/        # API and architecture reference
    │   ├── backend/      #   ORM, models, fields, methods, security, testing...
    │   ├── frontend/     #   OWL, services, hooks, registries, assets...
    │   ├── user_interface/ # View architectures, icons, SCSS
    │   ├── standard_modules/ # Account, payment modules
    │   └── upgrades/     #   Migration scripts and utilities
    ├── tutorials/        # Step-by-step tutorials
    │   ├── server_framework_101/ # Backend basics (15 chapters)
    │   ├── discover_js_framework/ # JS framework tutorial
    │   ├── master_odoo_web_framework/ # Advanced web framework
    │   └── website_theme/ # Website theme development
    └── howtos/           # How-to guides
        └── website_themes/ # Theme customization guides
```

## Requirements

- [Qoder](https://qoder.ai) — AI-powered IDE with skill support
- No additional dependencies required

## Attribution

This project includes material derived from the [Odoo 19 Documentation](https://www.odoo.com/documentation/19.0/), originally published by **Odoo SA** under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).

Modifications and additional content are shared under the same CC BY-SA 4.0 license. See [NOTICE](NOTICE) for details.

## License

[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

This project is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) — see [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
