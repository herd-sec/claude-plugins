# Herd Security for Claude Code

Checks each Claude Code tool call and prompt against your organization's Herd rules, and records them
under your name.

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

### Without a browser

The browser opens on macOS and on a Linux desktop. On Windows, over SSH or in a cloud session, Claude shows a
link and a code instead:

1. Open the link on any device where you are signed in to Herd, check the code, and approve.
2. Go back to Claude and send `herd connect`. Claude shows who approved and for which organization.
3. If both are yours, send `herd yes` within 5 minutes. If not, send `herd no`.

The link works for 10 minutes. Send `herd connect` at any time to get a new one. These messages are answered
by the plugin and never reach Claude. A cloud session keeps nothing when it ends, so each one asks again.

This is only for a session of your own. In a Slack channel or an automatic run these messages do nothing: your
organization's own package covers those, with no person named.

## What it sends

| Data | When |
| --- | --- |
| Your prompts | When you send one |
| Tool calls | Before each one runs |
| Tool results | After the tools Herd reads: shell commands, file reads and searches, web requests and MCP tools |
| Subagent starts and stops | As they happen |
| How Claude was started, and your Claude account's address if Claude gives it to the plugin | With each of these |

Everything goes to `api.herdsecurity.io` over HTTPS, and your Herd administrator can see it. Until you
choose **Connect** or send `herd yes`, the only thing sent is the request to sign in, which includes your
computer's name.

Your connection is kept in `~/.herd`, readable only by your account.

## What to expect

| Situation | What happens |
| --- | --- |
| A tool call breaks a rule your organization enforces | It is blocked, and Claude is told why |
| A prompt breaks a rule your organization enforces | It is not sent, and you are told why. Of the rules, only Herd's own prompt rules and rules your organization wrote to check prompts can block a prompt |
| Herd cannot be reached, or you have never connected | Claude Code carries on, unchecked |
| Your 90 days have ended | Herd stops checking and tells you so. The kinds of call your organization blocks when Herd can't be reached are blocked until you connect again, and so are your prompts if they are one of those kinds. If your organization blocks computers that are not linked to a person, every tool call is blocked |
| The computer was disconnected in Herd | Tool calls are refused until you connect again or remove the plugin |
| Your company already manages Herd's hooks on this computer | The plugin does nothing, so no call is sent twice. It cannot see hooks set through the Windows registry |

## For administrators

- **This plugin is opt-in.** People can remove it, so it does not enforce your rules. To enforce them,
  deploy Herd's managed settings, or require your organization's own package of this plugin in Claude.
  Both are in **AI Insights > Setup**.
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
| No browser opened | Send `herd connect` to get a link you can open on any device |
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
