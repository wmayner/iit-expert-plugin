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

**Gemini CLI**

```
gemini extensions install https://github.com/wmayner/iit-expert-plugin
```

For **claude.ai**, **Claude Desktop** and **Gemini** (gemini.google.com), follow <https://learniit.org/install>.

To compute IIT quantities, pair it with PyPhi's MCP server, described at
<https://pyphi.readthedocs.io/en/latest/howto/ai-assistants.html>.

## Updating

The connector is always current. The skill is a copy on your machine, and it
stays at the version you installed until you update it.

**Claude Code**

```
claude plugin update iit-expert@iit-expert
```

Restart Claude Code afterwards. To receive later versions without running the
command, run `/plugin`, open the Marketplaces tab, select `iit-expert` and
choose Enable auto-update.

**Codex**

```
codex plugin marketplace upgrade iit-expert
```

**Cursor**

Open Customize and click Refresh on the IIT Expert plugin.

**Gemini CLI**

```
gemini extensions update iit-expert
```

Restart Gemini CLI afterwards. To receive later versions automatically, pass
`--auto-update` when installing.

**claude.ai, Claude Desktop and Gemini**: follow the updating steps at
<https://learniit.org/install>.

## Keeping the skill current

The skill's source is maintained in the IIT Expert repository and copied here
with its `build/sync_plugin.py`, which also sets the version in every manifest.
Claude Code offers an update only when the version changes.
`scripts/check_manifests.py` runs on every push and fails if the manifests
disagree.

## Licence

CC BY 4.0 (see LICENSE). Quoted material remains under its authors' rights.
