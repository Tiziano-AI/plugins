<img src="assets/tiziano-ai.png" width="72" height="72" alt="">

# Tiziano AI plugins

Specialist skills and tools for **Codex and Claude Code**. Add the
**`tiziano-ai`** marketplace once, then install only what you need.

## Choose a plugin

| Plugin | What you can do | Before you use it |
| --- | --- | --- |
| [Charter Skills](https://github.com/Tiziano-AI/charter-skills) | Apply specialist methods to product decisions, design, engineering, research and creative work. | Mac-first skill library; tools depend on the task. |
| [Deck Studio](https://github.com/Tiziano-AI/deck-studio) | Shape a story and deliver HTML, PDF and native editable PowerPoint. | Local Node.js, npm, Python and package-local setup; LibreOffice and Poppler for PowerPoint render inspection. |
| [Voices](https://github.com/Tiziano-AI/voices) | Create reusable voices, audition speech and export the performance you selected. | Apple Silicon Mac or DGX Spark with the [Voices CLI and models](https://github.com/Tiziano-AI/voices/blob/main/PLUGIN.md) installed separately on that machine. |
| [Cloudflare Publish](https://github.com/Tiziano-AI/cloudflare-publish) | Give local HTTP(S) or pinned SSH services stable, protected hostnames. | macOS or Linux, separate uv-installed CLI, cloudflared, and your own Cloudflare account and DNS zone. |
| [T3 Workers](https://github.com/Tiziano-AI/t3-workers) · alpha | Delegate tasks to visible workers in your T3 environment. | Running T3, configured providers and a native MCP connection. |

Every plugin supports both hosts. Each repository explains setup, first use and
its limits. Installing a plugin does not install a separate application,
CLI or model, start work, publish anything, or grant provider access.

## Install

Run the commands in the installation you intend to change. Add the marketplace
only once. If it is already registered, skip the first command; if its pins
need refreshing, read [Update](#update) first.

The examples install Charter Skills. To choose another plugin, replace
`charter-skills` with `deck-studio`, `voices`, `cloudflare-publish` or
`t3-workers`.

### Codex

The desktop app's bundled CLI can differ from `codex` on your PATH.

```sh
codex plugin marketplace add Tiziano-AI/plugins
codex plugin add charter-skills@tiziano-ai --json
```

Note the returned `installedPath` for package-specific setup. In supported
desktop clients, you can also choose the plugin from the Plugins Directory
after adding the marketplace. Check discovery in a fresh local chat.

### Claude Code

```sh
claude plugin marketplace add Tiziano-AI/plugins
claude plugin install charter-skills@tiziano-ai --scope user
```

Run `/reload-plugins` where supported, or start a new session.

### Try Charter Skills

If you have an idea but are not sure how to turn it into useful work, invoke
Work Discovery and describe what you want to achieve:

- Codex: `$charter-skills:charter-work-discovery`
- Claude Code: `/charter-skills:charter-work-discovery`

For a clear task, ask for the work directly. The library supplies specialist
methods when they fit; it does not replace your standing instructions.

<a id="update-or-remove"></a>

## Update

Use the same host and configuration as for installation. Substitute the
plugin's catalog name for `charter-skills` in plugin-specific commands.

**Codex upgrades the marketplace, not just one plugin.** A changed catalog
can [reinstall every configured plugin](https://github.com/openai/codex/blob/a7bb0088b71ee078364f8c5a94bfb3596878019d/codex-rs/core-plugins/src/manager.rs#L3454-L3465)
from `tiziano-ai`, even at the same version. Codex can also do this
[at startup](https://github.com/openai/codex/blob/rust-v0.177.4/codex-rs/core-plugins/src/manager.rs#L3211-L3251).
For example, a new T3 Workers pin can mean you need to prepare Deck Studio's
local dependencies and Chrome again. Neither disabling a plugin nor skipping
the command protects its cached files. Keep work outside the plugin cache.

Check `codex plugin list --marketplace tiziano-ai --json` first. If you
already have the intended release, skip the upgrade. Run it only if you
can allow every configured plugin in this marketplace to be reinstalled.

```sh
codex plugin marketplace upgrade tiziano-ai
codex plugin list --marketplace tiziano-ai --json
```

Check the result for errors and review each affected plugin's version and
enablement. If the intended plugin still needs installation, run only the
[`plugin add` command](#codex) against the refreshed catalog.

**Claude Code:** refresh the catalog and update the named plugin in its
installation scope (here, user):

```sh
claude plugin marketplace update tiziano-ai
claude plugin update charter-skills@tiziano-ai --scope user
```

Reload plugins where supported or start a new session. Check what the host
selected, including any [Deck Studio runtime](https://github.com/Tiziano-AI/deck-studio/blob/main/docs/DISTRIBUTION.md#prepare-the-selected-package)
that needs preparing again. A plugin update does not upgrade a separate CLI.

## Remove

Remove the selected plugin, not the shared marketplace. Substitute its name
for `charter-skills`:

```sh
codex plugin remove charter-skills@tiziano-ai
```

Or, in Claude Code, preserve the plugin's data directory with `--keep-data`.
Uninstalling from the last scope can still
[remove saved options and secrets](https://code.claude.com/docs/en/plugins/cli-reference#plugin-uninstall).

```sh
claude plugin uninstall charter-skills@tiziano-ai --scope user --keep-data
```

Removing the marketplace can uninstall its other plugins. Follow each
product's removal guide for running work, external data and connections.

**Grokpair is no longer listed here.** In Claude Code, an installed
`grokpair@tiziano-ai` stops loading once the catalog refreshes. Remove it with
the command for your host, using `grokpair` as the plugin name. Its
[source stays public](https://github.com/Tiziano-AI/grokpair). To keep using
it, add `Tiziano-AI/grokpair` at tag `v2.3.4` as its own marketplace, then
install `grokpair@grokpair`.

## Maintaining this catalog

This repository contains two native manifests, not copies of the plugins:

- `.agents/plugins/marketplace.json` for Codex.
- `.claude-plugin/marketplace.json` for Claude Code.

Each plugin owns its source, version and release lifecycle. Where both
catalogs list a plugin, they select the same source commit and plugin directory.
The shared [release convention](AGENTS.md#release-convention) ties each
version to an immutable `v<version>` tag, its commit pin and installed payload.
Charter Skills and Cloudflare Publish use native `git-subdir` sources;
the other plugins live at their repository roots. Projects
outside this list are not distributed through this marketplace.

Validate catalog changes offline:

```sh
python3 -m unittest discover -s tests -v
claude plugin validate --strict .
```

These checks validate catalog structure, not installation or product behavior.
Qualify packaging changes with native installation in an isolated home,
without inference, OAuth or changes to live user configuration.

Native references: [Codex marketplace metadata](https://developers.openai.com/plugins/build/plugins#marketplace-metadata)
and [Claude marketplace sources](https://code.claude.com/docs/en/plugin-marketplaces#choose-a-plugin-source).

MIT licensed. Individual plugins retain their own licenses and support boundaries.
