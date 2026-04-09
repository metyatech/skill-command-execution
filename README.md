# skill-command-execution

Procedural how-to for the `command-execution` rule module in
[`metyatech/agent-rules`](https://github.com/metyatech/agent-rules).

The rule module defines invariants (what MUST and MUST NOT
hold). This skill provides the procedural detail for complying
with those invariants on real platforms.

## Installation

```sh
npx skills add metyatech/skill-command-execution --yes --global
```

## Topics covered

- Federated identity flow handoff to a real browser session
- Agent-browser session retry on Windows
- Privilege elevation fallback ladder when `sudo` is unavailable
- Destructive PowerShell file deletion safety procedures
- Avoiding interactive git prompts
- Diagnosing third-party tool failures against the latest stable
  release

## Relationship to rules

This skill MUST NOT duplicate the invariants in the
`command-execution` rule module. If you find a rule restated in
this skill, remove the duplicate from the skill and reference
the rule module by name instead.

## License

MIT — see [LICENSE](LICENSE).
