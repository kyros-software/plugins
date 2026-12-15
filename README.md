# Kyros plugins for Claude Code

The plugin marketplace of [Kyros Software](https://github.com/kyros-software) for
[Claude Code](https://code.claude.com).

## Install

Add the marketplace once, then install the plugins you want:

```
/plugin marketplace add kyros-software/plugins
/plugin install tandem@kyros-software
/plugin install catastro@kyros-software
```

## Plugins

| Plugin | What it does |
|---|---|
| [**tandem**](https://github.com/kyros-software/tandem) | A shared Chrome for you and Claude: you clear logins, captchas and certificates, Claude carries on in the same window, and it remembers how each site is navigated |
| [**catastro**](https://github.com/kyros-software/catastro) | A work registry for you and your agents: what is open, in progress or blocked, who has the ball, and an append-only journal of what was done |

Each plugin lives in its own repository, with its documentation, changelog and issues. This one only
holds the catalog, [marketplace.json](.claude-plugin/marketplace.json), where every plugin is pinned
to a released version.

## Support

- A problem with a plugin: open an issue in that plugin's repository.
- A problem with the catalog or the installation: open an issue here.
- A vulnerability: follow the [security policy](https://github.com/kyros-software/.github/blob/main/SECURITY.md)
  and do not open a public issue.

## License

The catalog is published under the [MIT license](LICENSE). Each plugin carries its own.
