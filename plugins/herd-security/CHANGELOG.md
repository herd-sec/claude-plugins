# Changelog

Every published version of Herd Security for Claude Code, newest first.

## 1.6.1 (2026-12-29)

- The README says which rules can block a prompt: Herd's own prompt rules, and rules your organization wrote to check prompts.
- The README says what is blocked once your 90 days have ended: prompts too, if your organization chose that, and every tool call if it blocks computers that are not linked to a person.

## 1.6.0 (2026-12-28)

- Waits longer for a tool call Herd is still checking with its AI, where your organization turned that on.

## 1.5.3 (2026-12-28)

- Each hook checks the plugin's script against its SHA-256 before running it, so a script changed on your computer does not run.

## 1.5.2 (2026-12-27)

- Keeps the count of tool calls Herd could not check when your computer's disk is slow to answer.

## 1.5.1 (2026-12-27)

- Reads your saved connection only from a regular file, so nothing put in its place can hold up a check.
- Says when a sign-in was declined on Herd's page, and stops asking about it.

## 1.5.0 (2026-12-27)

- Connects without a browser on the computer: Claude shows a link and a code, and you approve on any device.

## 1.4.0 (2026-12-27)

- Tells Herd whether a session is Claude Code or Claude Cowork, where Claude says so.
- Sends the address of the Claude account a session runs on, where Claude gives it to the plugin.
- Works from the package an administrator uploads for a whole Claude organization.

## 1.3.5 (2026-12-26)

- Rewrote the documentation and added this changelog.
- No change to what the plugin does.

## 1.3.4 (2026-12-26)

- First public release.
