# Bonkoungou plugins

Bonkoungou's plugin marketplace, for bcode, Claude Code and other agents that read Claude
Code's plugin format.

```
/plugin marketplace add JustinBKG/agent-plugins
/plugin install <plugin>@bonkoungou
```

Each plugin is a folder in `plugins/`, listed in `.claude-plugin/marketplace.json`.
Names are lowercase with hyphens, without a `bonkoungou-` prefix (the `@bonkoungou` part
already says where it comes from). Each release is tagged `<plugin>--v<version>`, matching
the `version` in its `plugin.json`.
