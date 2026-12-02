# Security and safety

## Reporting a problem

Please report privately, not in a public issue. Use the **Report a
vulnerability** button on this repository's **Security** tab:
https://github.com/sachnelson/get-unblocked/security/advisories/new

This is a small project maintained by one person. Reports are read and answered
as soon as possible, with no fixed response time.

## What to report

- **Anything that lets the plugin run code.** The plugin ships only markdown
  skills. A change that adds hooks, MCP servers, scripts, a `bin/` folder or
  `allowed-tools` would run on the computers of people who install it.
- **Instructions hidden in the skills**, such as invisible characters or text
  that tells the AI to do something other than coach the person.
- **Safety wording that fails.** For example, a skill that keeps coaching when
  someone says they are in danger, or that gives wrong crisis information.
  The crisis numbers in the skills cover the United States only.

## Supported versions

Only the latest commit on `main` is supported. There are no tagged releases
yet. To stay on a commit you have reviewed, pin the marketplace to it when you
add it (Claude Code v2.1.324 or later):

```
claude plugin marketplace add sachnelson/get-unblocked#d7f236801d7d11591a924842456ae8c22c47b3e9
```
