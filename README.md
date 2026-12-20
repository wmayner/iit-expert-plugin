# IIT Expert

IIT Expert helps an AI assistant answer questions about Integrated Information
Theory from the theory's primary literature: the IIT wiki, the papers, and a
glossary of the axioms, postulates and measures. The plugin installs two
things. The connector, served at `https://mcp.learniit.org`, gives the
assistant those sources. The `iit-expert` skill tells it to read them before
answering, and to cite where each claim comes from, instead of relying on what
it already believes about IIT. The same content is published at
[learniit.org](https://learniit.org).

## Work in progress

The corpus and glossary are still being checked against the sources, so some
answers will be incomplete. If the assistant says something wrong about IIT, or
can't answer a question it should be able to, please open an issue.

## Installation

**Claude Code**

```
claude plugin marketplace add wmayner/iit-expert-plugin
claude plugin install iit-expert@iit-expert
```

**Codex**

```
codex plugin marketplace add wmayner/iit-expert-plugin
codex plugin add iit-expert@iit-expert
```

**Cursor**

Open Customize → From GitHub Repository and enter `wmayner/iit-expert-plugin`.

**claude.ai and Claude Desktop**

Click Plugins in the sidebar (or Customize → Plugins), choose Add → Add
marketplace and enter `wmayner/iit-expert-plugin`. Then add the `iit-expert`
plugin, and on its page, under Connectors, add or connect the `iit-expert`
connector. If Add marketplace is missing, as it can be on Team and Enterprise
plans, <https://learniit.org/install> gives the steps for adding the connector
and the skill separately.

To compute IIT quantities, pair it with PyPhi's MCP server, described at
<https://pyphi.readthedocs.io/en/latest/howto/ai-assistants.html>.

## Updating

The connector is always current. The skill is a copy, on your machine or in
your account, and it changes only when that copy is updated.

**Claude Code**

```
claude plugin marketplace update iit-expert
claude plugin update iit-expert@iit-expert
```

The first command fetches the latest version from GitHub. Without it, the
second can report that you already have the latest version when you don't.
Then restart Claude Code, or run `/reload-plugins` in a session that is
already running. To receive later versions without running the commands, run
`/plugin`, open the Marketplaces tab, select `iit-expert` and turn on
auto-update.

**Codex**

```
codex plugin marketplace upgrade iit-expert
```

**Cursor**

Open Customize and click Refresh on the IIT Expert plugin.

**claude.ai and Claude Desktop**: a plugin added from the marketplace updates
on its own. If you uploaded the skill instead, download it again from
<https://learniit.org/install> and upload it in place of the earlier copy.

## Keeping the skill current

The skill's source is maintained in the IIT Expert repository and copied here
with its `build/sync_plugin.py`, which also sets the version in both manifests.
Claude Code offers an update only when the version changes.
`scripts/check_manifests.py` runs on every push and fails if the manifests
disagree.

## Licence

CC BY 4.0 (see LICENSE). Quoted material remains under its authors' rights.
