# Bonkoungou plugins

Bonkoungou's plugin marketplace, for bcode, Claude Code and other agents that read Claude
Code's plugin format.

```
/plugin marketplace add JustinBKG/agent-plugins
/plugin install <plugin>@bonkoungou
```

## Plugins

| Plugin | What it does | Where |
|---|---|---|
| `mt5` | MetaTrader 5: your account, prices and trading within limits you set ([source](https://github.com/JustinBKG/mt5-autopilot)) | Terminal (Claude Code, bcode): needs MT5 on your computer |

## Adding a plugin

Each plugin is a folder in `plugins/`, or a pointer to its own repository (`git-subdir` pinned to a release tag), listed in `.claude-plugin/marketplace.json`.
Names are lowercase with hyphens, without a `bonkoungou-` prefix (the `@bonkoungou` part
already says where it comes from). Each release is tagged `<plugin>--v<version>`, matching
the `version` in its `plugin.json`.
