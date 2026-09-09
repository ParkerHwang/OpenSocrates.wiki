# Architecture

OpenSocrates connects supported host surfaces to an authored reasoning catalog while keeping selection bounded, local, and fail-open.

## Current decision-point flow

The v1.3 default Claude/Codex submission hook delivers discovery guidance. The
active agent requests eligible methods when a judgment needs them, including later
judgments within the same request. The content-only native decision command uses
declared features, emits full canonical content and starts no separate model or
network request. Mechanical work returns no intervention. `--stream` retains
volatile availability state, invalidated by a context/epoch change or process end.
Reading acknowledgments are `agent_reported`; actual application stays unverified.

Other hosts keep their documented skill/bridge delivery model. See the current
[delivery guide](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/decision-points.md).

## Retained legacy adapter flow

The selector subprocess and artifact lifecycle below describe the compatibility
adapter, not the default v1.3 decision-point path.

```text
User request
  -> host hook or explicit /opensocrates entry
  -> fresh host-native selector
  -> intervene or pass through
  -> selected method IDs and complete authored content
  -> owner-only temporary artifact
  -> bounded hidden context for the active task
  -> grounding receipt where supported
  -> turn/session cleanup
```

## Main components

### Host integration

Claude and Codex adapters receive lifecycle events, normalize the request envelope, invoke selection, and deliver selected content using host-supported mechanisms. Host behavior differs, so capability claims are tracked per surface rather than inferred from shared code.

### Selector

The selector is a fresh host-native model process. It decides whether intervention is warranted and selects from the authored catalog. It has a 30-second internal deadline, does not retry, and does not maintain a selector conversation between user turns.

Claude selection runs in safe mode with built-in and MCP tools disabled. Managed policy settings and policy-configured hooks remain part of the host trust boundary. Codex can use bounded transcript context unless transcript access is disabled.

### Authored content

The `content/` tree contains policies, localization, method theory, procedures, and examples. The catalog currently includes 48 systems. Generated bundles must be changed through canonical source files and repository generators, not edited in generated output alone.

### Instruction artifact

When selection succeeds, OpenSocrates writes authored content to an owner-only Markdown artifact. The preferred Claude location is an ignored `.opensocrates` area in the current workspace; an owner-only OS temporary directory is the fallback. The artifact contains authored OpenSocrates content, not the raw prompt, transcript, workspace data, credentials, or selector reasoning.

### Grounding gate

Supported Claude hook surfaces use a read-only `PostToolUse(Read)` callback to record a keyed receipt for the exact current-turn artifact after a successful full-file read reaches its terminal marker. A missing receipt can request one bounded repair pass at `Stop`. The gate fails open and is evidence of the callback and marker, not proof that every byte was semantically understood.

Claude Chat surfaces do not execute plugin hooks, so they provide an explicit skill entry without automatic selection or the hook-based grounding gate.

### Lifecycle and cleanup

Turn artifacts and receipts are removed at `Stop`. A later `UserPromptSubmit` removes prior turn trees if Stop did not arrive, `SessionEnd` removes remaining session state, and `SessionStart` removes sufficiently old crash leftovers.

### Installer and desired state

The dependency-free Node.js installer downloads a tagged release, verifies release and file checksums, stages host packages, and activates them transactionally. Multi-host operations complete preflight checks before mutation and restore hosts already changed if activation fails. Desired version, channel, installed hosts, and bounded updater receipts live in owner-only local state.

## Trust boundaries

| Boundary | OpenSocrates guarantee | Outside the guarantee |
|---|---|---|
| Host model | Uses the existing authenticated Claude or Codex service | Host processing remains subject to that provider's terms and controls |
| Local records | No prompt, transcript, credentials, workspace content, or selector reasoning in OpenSocrates records | Other local software, backup, or sync tools may observe files they are permitted to read |
| Checksums | Detect changed or damaged installed files | Not a signature against an attacker who replaces the whole package and manifest |
| Grounding receipt | Authenticates an expected successful read callback and terminal marker | Does not prove complete semantic delivery or correct reasoning |
| Availability | Failure does not block the user's task | Selection can silently pass through when a host or hook is unavailable |

## Design invariants

- No OpenSocrates backend or telemetry.
- No API key required by OpenSocrates.
- Raw user content is not written to OpenSocrates diagnostics or artifacts.
- Selection is bounded and non-persistent.
- Failed selection is pass-through, not a task failure.
- Generated assets are reproducible from canonical sources.
- Capability and validation levels must remain explicit and evidence-backed.

## Related material

- [README architecture and use notes](https://github.com/ParkerHwang/OpenSocrates#use)
- [SECURITY.md](https://github.com/ParkerHwang/OpenSocrates/blob/main/SECURITY.md)
- [Repository documentation](https://github.com/ParkerHwang/OpenSocrates/tree/main/docs)
- [[Validation-and-Evidence]]
