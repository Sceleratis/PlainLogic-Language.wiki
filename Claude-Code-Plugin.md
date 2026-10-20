# Claude Code plugin

The **PlainLogic** plugin makes its `plainlogic` skill available as **`/plainlogic:plainlogic`**. The first name is the plugin namespace; the second is the skill. It can implement PlainLogic or requirements, convert intentional PlainLogic regions in source, and draft or validate logic on request. [Skill entry point](https://github.com/Sceleratis/PlainLogic-Language/blob/4319f11/skills/plainlogic/SKILL.md)

## Install from a local checkout

With Claude Code available, clone a checkout and install from it:

```powershell
git clone https://github.com/Sceleratis/PlainLogic-Language.git
cd PlainLogic-Language
claude plugin marketplace add .
claude plugin install plainlogic@plainlogic-local
```

If the repository is already cloned, open a terminal at its root and start with the marketplace command.

These commands are supported by **Claude Code 2.1.118**. Installation defaults to user scope in that version. Start a new Claude Code session after installation. For another client version, check `claude plugin marketplace add --help` and `claude plugin install --help`. Anthropic documents the [two-step marketplace and plugin installation flow](https://code.claude.com/docs/en/discover-plugins).

No npm install or build is needed to load the cloned plugin: its skill resources are checked in. The `.claude-plugin/plugin.json` manifest supplies plugin metadata, while `skills/` supplies the skill. The catalog is `.claude-plugin/marketplace.json`; its `./` source resolves to the repository root. [Manifest](https://github.com/Sceleratis/PlainLogic-Language/blob/4319f11/.claude-plugin/plugin.json) · [Catalog](https://github.com/Sceleratis/PlainLogic-Language/blob/4319f11/.claude-plugin/marketplace.json)

## Install from GitHub

As an alternative to the local source:

```powershell
claude plugin marketplace add Sceleratis/PlainLogic-Language
claude plugin install plainlogic@plainlogic-local
```

The remote default branch must contain the catalog, plugin metadata, and complete skill. This route cannot install unpublished changes that exist only in your checkout. It uses the same marketplace name, **`plainlogic-local`**, as the local route, so choose one source instead of registering both.

## Load for one session

For development, run this from the repository root without registering a marketplace:

```powershell
claude --plugin-dir .
```

To work in a different target project, start Claude Code from that project with an absolute path to the PlainLogic checkout:

```powershell
claude --plugin-dir "<absolute-path-to-PlainLogic-Language>"
```

This loads the plugin for that session. The namespace remains `/plainlogic:plainlogic`. See Anthropic's [local plugin-loading guidance](https://code.claude.com/docs/en/discover-plugins#jetbrains-non-interactive-runs-and-the-agent-sdk).

## Use the skill

In your target project's Claude Code session, enter:

```text
/plainlogic:plainlogic feature.plog
/plainlogic:plainlogic docs/requirements.md
/plainlogic:plainlogic src/request.lua
/plainlogic:plainlogic write docs/requirements.md
/plainlogic:plainlogic validate feature.plog
```

These are skill invocations inside Claude Code, not terminal executables. Bare input validates and then implements. `write` produces pseudocode; `validate` reviews it without implementing. The [shared workflow](https://github.com/Sceleratis/PlainLogic-Language/wiki/Using-PlainLogic) explains target selection, questions, and conversion boundaries.

## Standalone skill alternative

Copy the complete `skills/plainlogic/` folder into your target project's `.claude/skills/` directory:

```text
your-project/
  .claude/
    skills/
      plainlogic/
        SKILL.md
        agents/
        references/
        scripts/
        assets/
```

Preserve the folder's references, scripts, examples, and metadata. This follows Claude Code's [project skill discovery layout](https://code.claude.com/docs/en/skills#choose-where-skills-load). A standalone installation uses the shorter name:

```text
/plainlogic feature.plog
/plainlogic write docs/requirements.md
/plainlogic validate feature.plog
```

Choose standalone installation or plugin installation to avoid loading duplicate workflows. Python 3 is needed to run the bundled structural checker; the skill itself is interpreted by Claude Code. The package adds no hooks, MCP servers, or VS Code extension installation. See [VS Code Extension](https://github.com/Sceleratis/PlainLogic-Language/wiki/VS-Code-Extension) for editor setup and [Development and Packaging](https://github.com/Sceleratis/PlainLogic-Language/wiki/Development-and-Packaging) for ZIP creation and manifest checks.
