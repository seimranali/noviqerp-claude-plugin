# NoviqERP plugin

The plugin itself. See the [repository README](../../README.md) for what it does, how to install
it, and how access is granted.

```
/plugin install noviqerp --marketplace seimranali/noviqerp-claude-plugin
```

- `.claude-plugin/plugin.json` — the manifest
- `.mcp.json` — the connector: `https://erp.noviqtechnologies.net/mcp`, streamable HTTP, OAuth
- `skills/noviqerp-erp/SKILL.md` — how Claude is told to work with a company's books

Self-hosted installations change the URL in `.mcp.json` to their own origin.
