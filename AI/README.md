In this folder, you will find all AI coding agents relative informations (_Claude Code_, _Codex_, _Copilot_, _Cursor_, etc...)

**Table of contents :**
- [1. AGENTS.md](#1-agentsmd)
  - [1.1. Purpose](#11-purpose)
  - [1.2. Location and precedence](#12-location-and-precedence)
  - [1.3. Use with Claude Code](#13-use-with-claude-code)
  - [1.4. Writing tips](#14-writing-tips)
- [2. Skills](#2-skills)
  - [2.1. Purpose](#21-purpose)
  - [2.2. Useful skills repositories](#22-useful-skills-repositories)
  - [2.3. Install skills in Claude Code](#23-install-skills-in-claude-code)
    - [2.3.1. Method 1: JSON setting file](#231-method-1-json-setting-file)
    - [2.3.2. Method 2: Interactive](#232-method-2-interactive)
    - [2.3.3. Method 3: Organizations](#233-method-3-organizations)
  - [2.4. List installed plugins](#24-list-installed-plugins)

# 1. AGENTS.md
## 1.1. Purpose

`AGENTS.md` is a plain **Markdown** file used to give instructions to AI coding agents working on a project: it is a _README for agents_.  
It is an open format (see [agents.md][agents-md-official]) supported by most agents (_Codex_, _Copilot_, _Cursor_, _Gemini CLI_, etc...).

There is no required structure, any Markdown content is valid. Usual content:
- Rules of behaviour (ask before modifying, never commit, etc...)
- How to build and run tests
- Coding style and documentation conventions
- Project architecture, pitfalls to know

> [!TIP]
> An example file is available: [AGENTS.md](AGENTS.md)  
> It defines rules to: always present a dry-run and wait for confirmation before any modification, never commit, build and run tests after each change, and follow some coding style/Doxygen conventions.

## 1.2. Location and precedence

- Place the file at the **root of the repository**.
- In a monorepo, an `AGENTS.md` can also be placed in a sub-folder: the agent uses the **closest one** to the edited file, so sub-projects can have their own rules.
- Explicit user prompts always take precedence over the file content.

## 1.3. Use with Claude Code

_Claude Code_ (since `v2.1.277`) reads `AGENTS.md` natively, no `CLAUDE.md` is needed. Behaviour depends on the **Project instructions** option (`/config`):

| Mode | Behaviour |
|:-:|:-|
| `claude-md-or-agents-md` (default) | `AGENTS.md` is read **only if no `CLAUDE.md`** (nor `.claude/CLAUDE.md` or `CLAUDE.local.md`) exists in the working directory or above |
| `claude-md-and-agents-md` | Both are read: `CLAUDE.md` first, then `AGENTS.md` |
| `claude-md` | Only `CLAUDE.md` is read |

When used, _Claude Code_ reads:
- At session start: every `AGENTS.md` and `.claude/AGENTS.md` of the working directory and its parents
- On demand: the `AGENTS.md` of a sub-folder, when a file of this sub-folder is read (and it has no `CLAUDE.md` of its own)

> [!NOTE]
> - `AGENTS.local.md`, `AGENTS.override.md` and `.agents/` folder are **not** read.
> - With older versions (or to add _Claude_ specific instructions), create a `CLAUDE.md` which imports it:
>   ```md
>   @AGENTS.md
>   ```
>   An imported `AGENTS.md` is never read twice.

_Claude Code_ memory files can be stored at multiple levels:

| Scope | Location | Shared with team |
|:-:|:-:|:-:|
| User (all projects) | `~/.claude/CLAUDE.md` | :x: |
| Project | `./CLAUDE.md` or `./.claude/CLAUDE.md` | :white_check_mark: |
| Project (local only) | `./CLAUDE.local.md` | :x: |

> See [Claude Code - Memory][claude-code-doc-memory]

## 1.4. Writing tips

- Keep it **short and concrete**: the whole file is loaded in the agent context at each session.
- Write **rules**, not wishes: _"Always use braces for `if` bodies"_ is better than _"Try to write clean code"_.
- Explain the **why** of a rule when not obvious (_"one-line statements have caused too many bugs"_), the agent will apply it better on edge cases.
- Give exact commands (build, tests, linters) instead of describing them.
- Update it each time the agent repeats the same mistake.

# 2. Skills
## 2.1. Purpose

A **skill** is a folder containing a `SKILL.md` file (with YAML frontmatter `name` and `description`) and optional resources (references, scripts, templates).  
Unlike `AGENTS.md`, only the `name` and `description` are always loaded: the agent reads the full skill **only when the task needs it**. This allows to have a lot of specialized knowledge without filling the context.

```
skills/
└── my-skill/
    ├── SKILL.md
    └── references/
        └── details.md
```

Skills follow the open [Agent Skills][agent-skills-official] standard and are mainly distributed as _Claude Code_ **plugins**, through a **marketplace** (a git repository containing a `.claude-plugin/marketplace.json` file).

> See [Claude Code - Skills][claude-code-doc-skills] and [Claude Code - Plugins][claude-code-doc-plugins]

## 2.2. Useful skills repositories

| Subject | Repository | Marketplace name | Plugin name | Content |
|:-:|:-:|:-:|:-:|:-|
| Qt | [theqtcompanyrnd/agent-skills][skills-qt] | `qt-skills-and-tools` | `qt-development-skills` | Official Qt skills: Qt C++/QML code review, QML coding, QML tests and profiling, documentation, CMake project, Widgets to Quick migration, etc... + Qt Documentation MCP server |
| Home Assistant | [homeassistant-ai/skills][skills-home-assistant] | `home-assistant-skills` | `home-assistant-skills` | Best practices for automations, helpers, templates, scenes, blueprints, device control, dashboards, AppDaemon and backups |

## 2.3. Install skills in Claude Code
### 2.3.1. Method 1: JSON setting file

Declare them in the `.claude/settings.json` file of the repository, so the configuration is versioned and shared with anyone working on the project:
```json
{
  "extraKnownMarketplaces": {
    "qt-skills-and-tools": {
      "source": {
        "source": "github",
        "repo": "theqtcompanyrnd/agent-skills"
      },
      "autoUpdate": true
    },
    "home-assistant-skills": {
      "source": {
        "source": "github",
        "repo": "homeassistant-ai/skills"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "qt-development-skills@qt-skills-and-tools": true,
    "home-assistant-skills@home-assistant-skills": true
  }
}
```

> [!NOTE]
> - The key used in `extraKnownMarketplaces` must match the `name` field of the repository `.claude-plugin/marketplace.json` file.
> - Plugins are referenced in `enabledPlugins` with format `<plugin-name>@<marketplace-name>`.
> - Use `~/.claude/settings.json` instead to enable them for all your projects.
> - Auto-update is disabled by default for third-party marketplaces: `"autoUpdate": true` enables it (background refresh of the marketplace and its installed plugins after startup). It can also be toggled per user from `/plugin` > **Marketplaces**.
> - When a marketplace is declared in multiple settings files, the entry of the highest-precedence file is used **whole** (managed > project > user), fields are not merged. Only managed settings can lock `autoUpdate` (users can't toggle it).

> [!IMPORTANT]
> Plugins are **not installed automatically**:
> - Marketplaces are registered once the workspace trust dialog of the folder has been accepted.
> - `enabledPlugins` only **enables** plugins, each contributor must install them once per clone:
>   ```shell
>   claude plugin install qt-development-skills@qt-skills-and-tools --scope project
>   claude plugin install home-assistant-skills@home-assistant-skills --scope project
>   ```
>   Until then, `/plugin` > **Errors** reports them as _"isn't installed here"_.

### 2.3.2. Method 2: Interactive

Interactive, run inside _Claude Code_ (installation is not versioned with the repository):
```
/plugin marketplace add theqtcompanyrnd/agent-skills
/plugin install qt-development-skills@qt-skills-and-tools
```
Then run `/reload-plugins` (or restart _Claude Code_).

### 2.3.3. Method 3: Organizations

With an _Owner_ or _Primary Owner_ role on a _Claude for Teams_ or _Claude for Enterprise_ plan, plugins can be installed **for all developers** of the organization, through **managed settings**, from [claude.ai][claude-ai-admin-claude-code]:  
**Organization settings** > **Claude Code** > **Managed settings**

```json
{
  "extraKnownMarketplaces": {
    "qt-skills-and-tools": {
      "source": {
        "source": "github",
        "repo": "theqtcompanyrnd/agent-skills"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "qt-development-skills@qt-skills-and-tools": true
  }
}
```

Unlike a repository `.claude/settings.json`:
- Plugins are **installed automatically** at the start of the next session (settings are fetched at startup and then every hour)
- Users **can't override** them: disabling the plugin or toggling auto-update in `/plugin` has no effect
- Applies to all projects, not to a single repository

> [!TIP]
> - Use managed settings for skills needed company-wide (_Qt_), and repository `.claude/settings.json` for project specific ones (_Home Assistant_).
> - `strictKnownMarketplaces` (managed only) restricts the allowed marketplaces. If used, keep `{ "source": "skills-dir" }` in the list, otherwise local skills plugins stop loading.

> See [Claude Code - Settings][claude-code-doc-settings] and [Claude Code - Plugins for organizations][claude-code-doc-plugins-org]

## 2.4. List installed plugins

Run inside _Claude Code_:
```
/plugin
```

Available tabs:
- **Installed**: installed plugins, with their scope (`user`, `project`, `local`, `managed`) and status (enabled/disabled)
- **Marketplaces**: registered marketplaces (auto-update can be toggled from here)
- **Errors**: plugins enabled but not installed, loading errors, etc...

> [!NOTE]
> Plugins files are always stored under `~/.claude/plugins/`, whatever the scope (the scope only defines which settings file enables the plugin).

<!-- Links of this repository -->

<!-- External links -->
[agents-md-official]: https://agents.md/
[agent-skills-official]: https://agentskills.io/

[claude-ai-admin-claude-code]: https://claude.ai/admin-settings/claude-code

[claude-code-doc-memory]: https://code.claude.com/docs/en/memory
[claude-code-doc-plugins]: https://code.claude.com/docs/en/plugins
[claude-code-doc-plugins-org]: https://code.claude.com/docs/en/plugins/org
[claude-code-doc-settings]: https://code.claude.com/docs/en/settings
[claude-code-doc-skills]: https://code.claude.com/docs/en/skills

[skills-qt]: https://github.com/theqtcompanyrnd/agent-skills
[skills-home-assistant]: https://github.com/homeassistant-ai/skills
