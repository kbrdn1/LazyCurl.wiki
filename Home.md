# LazyCurl Documentation

> A powerful Terminal User Interface (TUI) HTTP client combining Lazygit's elegant interface with Postman's API testing capabilities.

## Quick Links

| Getting Started | Core Features | Advanced |
|-----------------|---------------|----------|
| [Installation](Installation) | [Collections](Collections) | [Import/Export](Import-Export) |
| [Quick Start](Getting-Started) | [Environments](Environments) | [External Editor](External-Editor) |
| [Keybindings](Keybindings) | [Configuration](Configuration) | [Session Persistence](Session) |

## Documentation Structure

### Getting Started

- **[Installation](Installation)** - Install LazyCurl on your system
- **[Quick Start](Getting-Started)** - Create your first request in minutes
- **[Keybindings](Keybindings)** - Complete keyboard shortcuts reference

### User Guide

- **[Collections](Collections)** - Organize requests in folders and collections
- **[Environments](Environments)** - Manage variables across environments
- **[Configuration](Configuration)** - Customize themes, keybindings, and settings

### Features

- **[Import/Export](Import-Export)** - Import from cURL, OpenAPI, Postman; Export to cURL
- **[External Editor](External-Editor)** - Edit request bodies in vim, VS Code, etc.
- **[Session Persistence](Session)** - Automatic state save and restore
- **[Console](Console)** - Request history and logging
- **[CLI Reference](CLI)** - Command-line interface and automation

### Reference

- **[Statusbar](Statusbar)** - Statusbar component API reference
- **[Architecture](Architecture)** - Technical architecture and design

---

## Feature Overview

### Interface

```
┌─Collections────────┬─Request──────────────────────────┐
│                    │ POST    {{base_url}}/api/users   │
│ ▼ My API           │──────────────────────────────────│
│   ▶ Users          │ Params │ Auth │ Headers │ Body   │
│     GET  /users    │──────────────────────────────────│
│     POST /users    │ {                                │
│   ▶ Products       │   "name": "{{user_name}}"        │
│                    │ }                                │
│                    ├─Response─────────────────────────┤
│                    │ 201 Created  │ 142ms │ 1.2 KB    │
│                    │──────────────────────────────────│
│                    │ Body │ Headers │ Cookies │Console│
└────────────────────┴──────────────────────────────────┘
 NORMAL │ POST │ My API > Users │ dev │ ?:help
```

### Vim Modes

| Mode | Description | Activation |
|------|-------------|------------|
| **NORMAL** | Navigate, execute commands | `Esc` |
| **INSERT** | Edit text fields | `i`, `a`, `Enter` |
| **VIEW** | Browse responses (read-only) | Auto in Response |
| **COMMAND** | Execute commands | `:` |
| **JUMP** | Quick navigation | `f` |

### Key Features

| Feature | Description |
|---------|-------------|
| **Multi-Panel Layout** | Collections, Request, Response in one view |
| **Vim Navigation** | `h/j/k/l` navigation, modal editing |
| **Collections** | Organize requests in folders (JSON files) |
| **Environments** | Variable substitution with `{{var}}` syntax |
| **Import/Export** | cURL, OpenAPI 3.x, Postman collections |
| **External Editor** | Edit in vim, VS Code, nano, etc. |
| **Session Persistence** | Auto-save/restore application state |
| **Jump Mode** | vim-easymotion style navigation |

---

## Version

This documentation covers **LazyCurl v1.2.0**.

### Changelog

- **v1.2.0** - Postman import/export, OpenAPI security schemes
- **v1.1.0** - cURL import/export, Jump mode navigation
- **v1.0.0** - Initial stable release

---

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for development guidelines.

## License

LazyCurl is [MIT licensed](../LICENSE).
