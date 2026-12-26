<p align="center">
  <img src="plugins/herd-security/logo.png" alt="Herd Security" width="96" height="96">
</p>

<h1 align="center">Herd Security plugins for Claude</h1>

<p align="center">
  Official Claude Code plugins from Herd Security.<br>
  <a href="https://www.herdsecurity.io">Website</a> · <a href="plugins/herd-security/README.md">Documentation</a> · <a href="plugins/herd-security/CHANGELOG.md">Changelog</a> · <a href="SECURITY.md">Security</a> · <a href="mailto:support@herdsecurity.io">Support</a>
</p>

[Herd Security](https://www.herdsecurity.io) is a human risk platform. This repository is Herd's plugin marketplace for
[Claude Code](https://code.claude.com/docs): the place Claude Code installs Herd's plugins from, and
updates them from.

## Plugins

| Plugin | Version | What it does |
| --- | --- | --- |
| [**Herd&nbsp;Security**](plugins/herd-security/README.md) | [1.3.5](plugins/herd-security/CHANGELOG.md) | Checks your Claude Code tool calls against your organization's Herd rules, and your prompts against Herd's prompt rules. |

## Quick start

You need Claude Code 2.1.157 or later, Node.js 18 or later, and an account in an organization that uses Herd.

```sh
claude plugin marketplace add herd-sec/claude-plugins
claude plugin install herd-security@herd
```

Start Claude Code again, and your browser opens to connect your computer to Herd. See
[the plugin's documentation](plugins/herd-security/README.md) for the steps, what it sends and how to remove it.

New to plugins? Read [Claude Code's guide to installing them](https://code.claude.com/docs/en/discover-plugins).

## Security and privacy

- The plugin is one readable script that needs only Node.js, with no packages to install. You can read exactly
  [what runs on your computer](plugins/herd-security/scripts/herd-claude-hook.mjs).
- It holds no password, token or organization name.
- No prompt or tool call is sent until you connect your computer to your organization.

Found a vulnerability? See [our security policy](SECURITY.md).

## Contributing

These files are generated from Herd's own source, so we can't merge pull requests here. Send bugs and
ideas to [support@herdsecurity.io](mailto:support@herdsecurity.io).

## License

[MIT](LICENSE)
