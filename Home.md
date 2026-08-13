# OpenSocrates

OpenSocrates is a local, open-source reasoning framework for Claude and Codex. It detects requests that benefit from deliberate reasoning, selects relevant systems from an authored catalog of 48 methods, and supplies the complete selected procedures to the active task. Straightforward factual or mechanical work can pass through unchanged.

> This wiki is the conceptual and operational guide. The repository README, SECURITY.md, CONTRIBUTING.md, tagged releases, and versioned source remain authoritative. If the wiki and a tagged release disagree, follow the tagged release documentation.

## Start here

- **Install or upgrade:** [README](https://github.com/ParkerHwang/OpenSocrates#install)
- **Understand the system:** [[Architecture]]
- **Check host behavior and limitations:** [[Host-Support-and-Installation]]
- **Contribute safely:** [[Development-and-Release-Workflow]]
- **Interpret validation claims:** [[Validation-and-Evidence]]
- **See active direction:** [[Roadmap]]
- **Report a vulnerability:** [SECURITY.md](https://github.com/ParkerHwang/OpenSocrates/blob/main/SECURITY.md)

## What OpenSocrates does

1. Receives a submitted request through a supported Claude or Codex surface.
2. Starts a fresh host-native selector with bounded inputs and no persistent selector session.
3. Decides whether deliberate reasoning would help and, when needed, chooses relevant authored methods.
4. Writes the complete selected content to an owner-only temporary Markdown artifact.
5. Adds bounded context instructing the active task to read and apply that content.
6. Cleans up turn and session artifacts through the host lifecycle.

The integration fails open: a timeout, unavailable selector, invalid output, unsafe context, or non-intervention decision does not block the user's task.

## Project principles

- **Selective, not universal:** intervene only when structured reasoning is useful.
- **Complete procedures:** use authored theory, steps, and examples rather than method-name hints.
- **Grounded application:** supported Claude hook surfaces verify that the selected artifact was read before accepting the grounding receipt.
- **Local integration:** OpenSocrates has no backend, adds no telemetry, and uses the user's existing host login.
- **Bounded claims:** implementation, local validation, release validation, and live host receipts are reported as different evidence levels.
- **Privacy by construction:** OpenSocrates records do not retain raw prompts, transcripts, credentials, workspace content, or selector reasoning.
- **Fail-open availability:** OpenSocrates does not execute the user's requested task and does not prevent the host from continuing when selection is unavailable.

## Repository map

| Path | Purpose |
|---|---|
| `src/opensocrates/` | Shared Python runtime and selectors |
| `content/` | Policies, localized messages, and 48 authored methods |
| `plugin-src/claude/` | Claude plugin templates |
| `plugin-src/codex/` | Codex plugin templates |
| `schemas/source/` | Canonical schema definitions |
| `schemas/v1/` | Generated public schemas |
| `installer/` | Dependency-free Node.js installer |
| `tools/` | Build, validation, lifecycle, security, and release tooling |
| `docs/` | Reproducible validation procedures and evidence receipts |

## Current development

The stable release is listed under [GitHub Releases](https://github.com/ParkerHwang/OpenSocrates/releases). Active work is developed through issues and pull requests; draft work must not be interpreted as released behavior. The current v1.2 direction includes question-led interventions and a more explicit, provenance-preserving adjudication framework, both still subject to review and release gates.

## Getting help

- Use a [bug report](https://github.com/ParkerHwang/OpenSocrates/issues/new) for reproducible failures.
- Use a feature request for a concrete user need and expected behavior.
- Do not include prompts, transcripts, credentials, private workspace paths, or other sensitive material in public reports.
- Use the private process in [SECURITY.md](https://github.com/ParkerHwang/OpenSocrates/blob/main/SECURITY.md) for vulnerabilities.
