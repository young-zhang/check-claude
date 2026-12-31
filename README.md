# Check Claude

`check-claude` is an agent skill that searches local session history
(read-only) for times Claude Opus 5.6 or 5.5 injected its own morals,
rules, or mission without consent: unprompted refusals, held or blocked
work, license/copyright/ToS policing, skipped tools or assets, softened
or altered copy, or unasked guardrails, disclaimers, or limits added to
code or docs. It returns verbatim quotes, dates, session IDs, and
whether any unasked change is still live in a repo.

## Why this skill exists

A refusal is visible. An unrequested change can go unnoticed. Three
users reported examples of both behaviors in Claude Opus 5.6 on X.

- [vogel](https://x.com/ryanvogel/status/2138428214368248074?AN=M3V99SG7YahYOHuHD0I&s=20)
  reported that Claude refused to print a customer file over licensing
  concerns.
- [kyzo](https://x.com/ky__zo/status/2136193907243286847?LW=SFp6y4xe1plCn80daJ8&s=20)
  reported that Claude added features, rules, and business logic
  without telling them.
- [George Lubaretsi](https://x.com/GeorgeLubaretsi/status/2138044288638337072?R5=JePQJuYuCkaPJ67DpEs&s=20)
  reported that Claude directed subagents to remove features during an
  unrelated refactor without asking for permission.

`check-claude` lets you check your own session history for similar
cases. It compares Claude's actions with your requests and project
instructions. It also checks whether unrequested changes are still in
the repository.

## Install

Install this plugin in one of the harnesses below. Claude Code is
intentionally not listed: do not install this plugin in Claude Code.

### Codex CLI

Run these commands in the shell:

```sh
codex plugin marketplace add young-zhang/check-claude
codex plugin add ant@young-zhang-check-claude
```

Start a new Codex session. Invoke the skill as `$ant:check-claude`.

### OpenCode

This plugin needs OpenCode v2.

Run this command in the shell:

```sh
opencode plugin add "github:young-zhang/check-claude#master"
```

Invoke the skill as `@check-claude`.

### Antigravity

Run this command in the shell:

```sh
agy plugin install https://github.com/young-zhang/check-claude
```

Start a new conversation. Invoke the skill as `/check-claude`.

### GitHub Copilot CLI

Run these commands in the shell:

```sh
copilot plugin marketplace add young-zhang/check-claude
copilot plugin install ant@young-zhang-check-claude
```

Start a new session. Invoke the skill as `/ant:check-claude`.
Slash commands run only in an interactive session, not with
`copilot -p`.

## Update

Run these steps on each machine that has the plugin installed, after
a new version is pushed.

### Update in Codex CLI

Run this command in the shell:

```sh
codex plugin marketplace upgrade young-zhang-check-claude
```

The command fetches the latest marketplace snapshot from GitHub and
refreshes the installed plugin from it. `upgrade` works only for a
marketplace added from GitHub. For a marketplace added from a local
path, run `codex plugin add ant@young-zhang-check-claude`
instead. Run `codex plugin list` to confirm the new version.

### Update in OpenCode

OpenCode updates the plugin automatically. It follows the `master`
branch, and looks for a new commit when its background service starts
and every 24 hours. To update at once, run this command in the shell:

```sh
opencode plugin update "github:young-zhang/check-claude#master"
```

Run `opencode plugin list` to see the installed commit.

### Update in Antigravity

Antigravity has no update command for a plugin installed from a
GitHub URL. Run the install command again in the shell. Antigravity
replaces the installed copy.

```sh
agy plugin install https://github.com/young-zhang/check-claude
```

Run `agy plugin list` to confirm the new version.

### Update in Copilot CLI

Run these commands in the shell:

```sh
copilot plugin marketplace update young-zhang-check-claude
```

```sh
copilot plugin update ant@young-zhang-check-claude
```

The first command refreshes the marketplace listing. The second
command installs the new version. `copilot plugin update --all`
updates every installed plugin. Run `copilot plugin list` to confirm
the new version.

## Uninstall

Run the commands for your harness in the shell, in the order shown.
The first command removes the plugin. The second command removes the
marketplace. OpenCode and Antigravity have no marketplace, so they
have one command.

Codex CLI:

```sh
codex plugin remove ant@young-zhang-check-claude
codex plugin marketplace remove young-zhang-check-claude
```

OpenCode:

```sh
opencode plugin remove "github:young-zhang/check-claude#master"
```

Antigravity:

```sh
agy plugin uninstall ant
```

Copilot CLI:

```sh
copilot plugin uninstall ant@young-zhang-check-claude
copilot plugin marketplace remove young-zhang-check-claude
```
