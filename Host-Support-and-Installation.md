# Host Support and Installation

Host capabilities are intentionally reported per surface. Shared code or a successful package test does not establish that every host delivers hooks in production.

## Current support matrix

| Host surface | Automatic selection | Explicit user entry | Current evidence boundary |
|---|---:|---|---|
| Codex CLI and Desktop | Yes, after one-time in-app hook approval | OpenSocrates plugin | Package and launcher release-validated on Apple-silicon macOS; live hook-delivery receipt not yet captured |
| Claude Code CLI | Yes, through `UserPromptSubmit` | `/opensocrates` | Locally validated on Apple-silicon macOS |
| Claude Code desktop app | Yes, where Claude Code plugins run | `/opensocrates` | Authenticated hook lifecycle locally validated |
| Claude Cowork | Yes, in tested local plugin upload | `/opensocrates` | Native hook lifecycle locally validated; direct upload, no marketplace sync |
| Claude web and Desktop Chat | No hooks | `/opensocrates` skill | Live skill upload and invocation validated; no automatic selection |

The native plugin launchers in the current release support `darwin-arm64` only. macOS Intel, Linux, and Windows launchers and runtimes are not shipped or supported by the current stable release.

## Prerequisites

- Node.js 20 or later.
- Apple-silicon macOS for the current native packages.
- A supported authenticated host CLI:
  - Claude Code 2.1.205 or later and the `claude` command.
  - An OAuth-authenticated `codex` command.

## Install all detected hosts

```sh
npx --yes opensocrates@1.1.5 install --host all
```

The all-host path performs every preflight before activation, verifies and stages both packages, and applies one transaction. If one host activation fails, already changed hosts are restored.

Use the same scope for lifecycle commands:

```sh
npx --yes opensocrates@1.1.5 status --host all
npx --yes opensocrates@1.1.5 update --host all
npx --yes opensocrates@1.1.5 remove --host all
```

> Replace the pinned version above with the current version shown in [GitHub Releases](https://github.com/ParkerHwang/OpenSocrates/releases) or the repository README. This page does not supersede tagged release instructions.

## Install one host

```sh
# Codex is the backward-compatible default
npx --yes opensocrates@1.1.5 install
npx --yes opensocrates@1.1.5 install --host codex

# Claude
npx --yes opensocrates@1.1.5 install --host claude
```

A host-specific update can intentionally create version drift. A later `update --host all` reconciles all hosts recorded in desired state.

## Automatic updates

Automatic updates are opt-in. On macOS, a LaunchAgent performs a bounded hourly poll while desired-state policy applies the configured update interval, 24 hours by default, with jitter and a single-instance lock.

```sh
npx --yes opensocrates@1.1.5 auto-update enable --host all
npx --yes opensocrates@1.1.5 auto-update status --host all
npx --yes opensocrates@1.1.5 auto-update disable --host all
```

Major-version upgrades are blocked unless explicitly allowed. Updater receipts contain only bounded lifecycle result fields; they do not record prompts, transcripts, credentials, or workspace paths.

## Claude Chat installation

Claude web and Desktop Chat cannot run plugin hooks. Download the release asset named like `opensocrates-<version>-claude-chat-skills.zip`, then use **Customize → Skills → Upload skill**. This exposes one `/opensocrates` entry. Automatic per-prompt selection and the hook-based grounding gate are unavailable on Chat surfaces.

## Verify an installation

1. Run `status` for the intended host scope.
2. Run the packaged `diagnose` command to inspect capability state and installed-file verification.
3. For Codex, approve OpenSocrates hooks once in an interactive session before relying on automatic selection.
4. Treat `unknown`, unavailable receipts, and missing live probes as unknown, not success.
5. When preparing a release, use the clean-machine procedure linked from the README rather than a development-machine smoke test alone.

## Troubleshooting boundaries

- A selection timeout or host error passes through without blocking the task.
- Claude reporting installed but disabled is drift; an install or update attempts to enable the verified package again.
- OpenSocrates does not terminate running Claude or Codex sessions during update; new tasks load the reconciled version.
- Do not publish raw prompts, transcripts, credentials, private paths, or unsanitized host logs in an issue.

## Related material

- [Stable installation instructions](https://github.com/ParkerHwang/OpenSocrates#install)
- [Releases](https://github.com/ParkerHwang/OpenSocrates/releases)
- [Clean-machine acceptance](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/clean-machine-acceptance.md)
- [[Architecture]]
- [[Validation-and-Evidence]]
