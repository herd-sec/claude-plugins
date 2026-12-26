# Herd Security for Claude Code

Herd checks each Claude Code tool call against the rules your organization set, and records your
prompts and tool calls under your name. Only Herd's own prompt rules, or a rule on the model, can block a
prompt. This plugin is for people whose organization uses Herd. It holds no password,
token or organization name, and it is the same file for everyone.

## Install

Unpack the zip your Herd administrator gave you into your Claude Code skills folder, then start Claude
Code again:

```sh
unzip herd-security.zip -d ~/.claude/skills
```

Once Herd has published it at github.com/herd-sec/claude-plugins, you can install it from there
instead:

```sh
claude plugin marketplace add herd-sec/claude-plugins
claude plugin install herd-security@herd
```

## Connect

The next time you start Claude Code, your browser opens a page on your own computer with a short code.
Continue to Herd, sign in with your work account, check that Herd shows the same code, and approve. Your
computer then shows the organization, its email domains and the address of the person who approved:
choose Connect only if they are yours. Where Herd cannot confirm the address or the organization, a check
page comes first: compare the organization name with the one your Herd administrator told you. You do this again about every three months.
If you don't, Herd stops checking your tool calls and tells you so, and the kinds of call your organization
blocks when Herd can't be reached are blocked until you connect again. An administrator must have turned on Herd's
hooks for your organization first.

If no browser can open here, Claude Code tells you once that this computer is not connected and what to do.

Until you choose Connect, nothing is sent except the request to sign in, which includes your computer's name.

## What it sends

Your prompts, each tool call before it runs, the results of the tools Herd reads, and when a subagent
starts and stops. They go to https://api.herdsecurity.io over HTTPS. Your Herd administrator can see them. The link to
you is kept in `.herd` in your home folder, readable only by your account.

## Where it works

It covers Claude Code. Claude Cowork and Claude Tag are not confirmed: nobody has seen Herd record a session from either through this plugin.

- Each computer needs Claude Code 2.1.157 or later, and Node 18 or later. Without Node, Claude Code shows a hook error and carries on, and Herd sees nothing.
- The sign-in opens a browser on macOS and on a Linux desktop. It does not on Windows, over SSH or in a cloud session: Claude Code tells people there once that they are not connected, and they connect from Claude Code in their Herd portal.
- Before it connects, a person's computer shows a check page unless Herd can confirm the approver's email address and that address is on one of the email domains Herd has for your organization. Ask Herd to add your domains first, or everyone sees it.
- Herd can confirm the address of someone who signs in with a password, Okta, Google Workspace or most other single sign-on. It can't for Sign in with Slack, or for Microsoft Entra unless Entra tells Herd the address is verified. Those people always see the check page: tell them the organization name to expect, so they can compare it.
- Herd takes about 60 of these sign-ins a minute from one office network. Past that, a person is asked another time they start Claude Code.
- On a computer that already has your company's Herd hooks, the plugin does nothing, so no call is sent twice. It cannot see hooks set through the Windows registry.
- People can remove it, and calls go ahead when Herd cannot be reached or the person has never signed in. On a computer that was disconnected, tool calls are refused until it is connected again or the plugin is removed. A connection also ends by itself after 90 days: until the person connects again, only the kinds of call you chose to block when Herd can't be reached are blocked. To enforce rules, use managed settings.

## Remove

If you used the zip, delete `~/.claude/skills/herd-security`. If you used the marketplace:

```sh
claude plugin uninstall herd-security@herd
```

To disconnect the computer as well, open Claude Code in your Herd portal.
