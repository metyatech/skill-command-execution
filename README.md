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

- Evidence-based sandbox route selection and scoped native approval
- Federated identity flow handoff to a real browser session
- Agent-browser session retry on Windows
- OS-admin elevation only when necessary and explicitly permitted
- Destructive PowerShell file deletion safety procedures
- Avoiding interactive git prompts
- Diagnosing third-party tool failures against the latest stable
  release

## Evidence-based sandbox routing

Use the global `command-execution` Sandbox policy to choose between the normal
sandbox, native approval, or reporting a blocker. **Match evidence to the
operation and environment**; an old observation is not a permanent allowlist.

1. Identify the backend, version, OS and environment, and the original scoped
   command. For a suite, include the required child operations and inspect
   relevant existing capability evidence.
2. Compare matching evidence. A known, established failure for that operation
   and environment means requesting approval for the original full command
   before invocation. Otherwise, run in the normal sandbox.
3. If a command in the sandbox produces a new, specific sandbox failure
   signature, request native approval once for that same original command and
   working directory. Use the platform's configured reviewer and include a
   brief reason based on the observed evidence. Do not submit a standalone
   probe, blanket approval, or global security change.
4. If approved, run the exact command once and verify its exit code and every
   assertion. A complete equivalent host pass satisfies the gate; no additional
   MXC pass or product change solely for MXC is required. A partial run, skip,
   nonzero exit, or failed assertion is not a pass.
5. If approval is refused, unavailable, or fails, report the gap without
   bypassing the control or retrying unchanged prerequisites. Apply the global
   failure handling to command failures.

### Evidence to record

- Backend and version, OS, and relevant environment details
- Original command and working directory, including required suite children
- Observed failure and any matching host control result
- Evidence source and observation date; historical evidence may no longer apply

Auth, lock, timeout, and configuration errors alone do not establish a sandbox
capability failure. Diagnose them normally. On Windows, a junction or hard-link
failure is distinct from a native OS symlink privilege failure.

### Codex request example

When matching evidence requires approval before the suite runs, submit the
**original suite command** through the configured native approval mechanism.
For Codex with the `require_escalated` request field, the request can look like
this:

```js
{
  cmd: 'npm test',
  workdir: '<repository working directory>',
  sandbox_permissions: 'require_escalated',
  justification: 'MXC 0.172.0 on Windows failed a required local bare Git push in this suite; the matching host run passed.'
}
```

These are illustrative tool arguments, not a command to bypass controls or an
unconditional approval. Use the actual full command and working directory, and
the reviewer configured for the platform. If the suite is unknown or the
operation is a read/status check, use the normal sandbox. For a new junction
failure, request approval once for the original command. For auth, lock,
timeout, or a genuine product failure, diagnose normally.

### Historical Windows observations

On 2026-11-26, MXC A/B observations on Windows versions 0.163.0 and 0.172.0
included failures involving MSYS startup/namespace setup, local bare Git
push/fetch, PowerShell 5.1 registry/default policy, and junction/hard-link
operations. Worktree operations, PowerShell 7, and process-scoped
`RemoteSigned` passed in those observations. A native OS symlink privilege issue
was a separate condition. These dated results illustrate how to record evidence;
they are not a current blanket allowlist. A newer or different environment
requires applicable evidence.

## Windows procedures

- Match syntax and quoting to the actual PowerShell interpreter. For `.cmd` and
  `.bat`, use BOM-free CRLF and the matching code page. For Windows PowerShell
  5.1 scripts containing Japanese text, use UTF-8 with BOM.
- For headless console children from a windowless parent, do not launch with
  PowerShell's direct `&` invocation. Use a documented headless launch method
  and verify the actual launch.
- For MXC junction failures, `fs.symlinkSync(target, link, 'junction')` creates
  a junction; it is not a native symlink-privilege probe. Distinguish sandbox
  capability failures from genuine OS privilege limits using the global
  approval policy. Redirected `%TEMP%` and `%LOCALAPPDATA%` do not prove a host
  capability failure.
- For deletion, use the skill's path-resolution, attribute-normalization and
  PowerShell/.NET deletion procedures; verify the intended target and result.

## Relationship to rules

This skill MUST NOT duplicate the invariants in the
`command-execution` rule module. If you find a rule restated in
this skill, remove the duplicate from the skill and reference
the rule module by name instead.

## License

MIT — see [LICENSE](LICENSE).
