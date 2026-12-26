# Herd Security for Claude Code

Checks each Claude Code tool call against your organization's Herd rules, and records your prompts and
tool calls under your name.

This plugin is for people whose organization uses [Herd](https://www.herdsecurity.io). It is the same for everyone and
holds no password, token or organization name.

## Requirements

- Claude Code 2.1.157 or later
- Node.js 18 or later. Without it, Claude Code shows a hook error and carries on, and Herd checks nothing
- A Herd account in an organization whose administrator has turned on Herd's hooks

It works with Claude Code. Claude Cowork and Claude Tag are not confirmed.

## Install

```sh
claude plugin marketplace add herd-sec/claude-plugins
claude plugin install herd-security@herd
```

If your Herd administrator gave you a zip instead, unpack it into your Claude Code skills folder:

```sh
unzip herd-security.zip -d ~/.claude/skills
```

Then start Claude Code again. Use one way or the other, not both.

## Connect

1. Start Claude Code. Your browser opens a page on your own computer with a short code.
2. Continue to Herd and sign in with your work account.
3. Check that Herd shows the same code, and approve.
4. Your computer shows the organization, its email domains and the address of the person who approved.
   Choose **Connect** only if they are yours.

If Herd cannot confirm the address or the organization, you see a page asking you to check them first.
Compare the organization name with the one your Herd administrator gave you.

A connection lasts 90 days. After that, connect again the same way.

The browser opens on macOS and on a Linux desktop. On Windows, over SSH or in a cloud session, open
Claude Code in your Herd portal and follow the steps there.

## What it sends

| Data | When |
| --- | --- |
| Your prompts | When you send one |
| Tool calls | Before each one runs |
| Tool results | After the tools Herd reads: shell commands, file reads and searches, web requests and MCP tools |
| Subagent starts and stops | As they happen |

Everything goes to `api.herdsecurity.io` over HTTPS, and your Herd administrator can see it. Until you
choose **Connect**, the only thing sent is the request to sign in, which includes your computer's name.

Your connection is kept in `~/.herd`, readable only by your account.

## What to expect

| Situation | What happens |
| --- | --- |
| A tool call breaks a rule your organization enforces | It is blocked, and Claude is told why |
| A prompt breaks a rule | Only Herd's own prompt rules, or a rule about which AI model you use, can block a prompt |
| Herd cannot be reached, or you have never connected | Claude Code carries on, unchecked |
| Your 90 days have ended | Herd stops checking and tells you so. The kinds of call your organization blocks when Herd can't be reached are blocked until you connect again |
| The computer was disconnected in Herd | Tool calls are refused until you connect again or remove the plugin |
| Your company already manages Herd's hooks on this computer | The plugin does nothing, so no call is sent twice. It cannot see hooks set through the Windows registry |

## For administrators

- **This plugin is opt-in.** People can remove it, so it does not enforce your rules. To enforce them,
  deploy Herd's managed settings from **AI Insights > Setup**.
- **Ask Herd to add your email domains first.** Otherwise everyone sees the extra check page when they
  connect.
- **Some sign-ins always see that page:** Sign in with Slack, and Microsoft Entra unless Entra tells Herd
  the address is verified. Tell those people the organization name to expect.
- **Large offices:** Herd takes about 60 sign-ins a minute from one network. Past that, a person is
  asked another time they start Claude Code.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Claude Code shows a hook error | Install Node.js 18 or later, then start Claude Code again |
| No browser opened | On Windows, over SSH or in a cloud session, connect from Claude Code in your Herd portal |
| Nothing of yours appears in Herd | Check that you connected. If your company manages Herd's hooks on this computer, the plugin leaves the work to them |
| Tool calls are refused | The computer was disconnected in Herd. Connect again, or remove the plugin |

## Update

```sh
claude plugin marketplace update herd
claude plugin update herd-security@herd
```

If you used a zip, delete `~/.claude/skills/herd-security` and unpack the new one.

## Remove

```sh
claude plugin uninstall herd-security@herd
```

If you used a zip, delete `~/.claude/skills/herd-security`. To disconnect the computer as well, open
Claude Code in your Herd portal.

## Support

Email [support@herdsecurity.io](mailto:support@herdsecurity.io). To report a vulnerability, email
[security@herdsecurity.io](mailto:security@herdsecurity.io).

[Changelog](CHANGELOG.md) · [Privacy policy](https://www.herdsecurity.io/privacy) · [Terms of service](https://www.herdsecurity.io/terms) · [MIT License](LICENSE)
