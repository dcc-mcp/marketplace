# Built-in DCC skill migration

Base skills shipped with an adapter are already discovered when that adapter
starts. They are not marketplace packages.

If an older marketplace install exists, remove only that duplicate copy, then
reload the affected DCC. Install the standalone CLI using the
[CLI repository guide](https://github.com/dcc-mcp/dcc-mcp-cli) first;
older installations may provide only the compatible `dcc-mcp-cli` command.

```bash
dccmcp marketplace uninstall dcc-mcp-maya-skills --dcc maya
dccmcp marketplace uninstall dcc-mcp-blender-skills --dcc blender
dccmcp marketplace uninstall dcc-mcp-houdini-skills --dcc houdini
dccmcp reload-skills --dcc-type <dcc>
```

Uninstalling these old marketplace packages does not remove adapter-bundled
skills. Install the adapter release itself to update base skills; use the
marketplace for optional extensions, asset providers, and studio tools.
