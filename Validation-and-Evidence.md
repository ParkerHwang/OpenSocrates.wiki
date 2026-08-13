# Validation and Evidence

OpenSocrates separates implementation from evidence. A feature existing in source does not by itself prove that a host delivered its hook, that a clean installation works, or that the feature improves answer quality.

## Evidence levels

| Level | Meaning | Appropriate claim |
|---|---|---|
| **Implemented** | The integration exists in source and ships in a package | “Implemented for this host” |
| **Locally validated** | Exercised end to end on a maintainer machine | “Locally validated on the named environment” |
| **Release-validated** | Exercised by a repeatable release gate on every build | “Release-validated for the exact covered boundary” |
| **Experimental / no live probe receipt** | Implemented but no captured receipt shows live host delivery | “Experimental” or capability `unknown` |

These levels are not interchangeable. Package validation does not prove hook delivery. A live hook receipt on one host version does not prove every version or surface. An offline unit test does not prove authenticated service behavior.

## Evidence types

### Offline repository checks

Deterministic formatting, lint, generated-content, documentation, security, smoke, installer, schema, and packaging checks. These are necessary for every change but cannot establish live host behavior.

### Authenticated probes

Opt-in checks that exercise a real authenticated Claude or Codex subprocess or host surface. They should be bounded, privacy-safe, version-specific, and excluded from ordinary offline CI unless their credentials and service behavior are explicitly intended.

### Clean-machine acceptance

A clean Apple-silicon Mac procedure validates the real installer, host homes, package registration, activation, lifecycle, upgrade, rollback, removal, checksums, and evidence collection without relying on a maintainer's development state.

### Timing and reliability matrices

Repeated structured-output or hook-latency measurements report the tested host version, attempt count, success count, distribution, timeout budget, and exact claim boundary. A single successful attempt is not a reliability result.

### Evidence receipts

Privacy-safe receipts record only fields needed to support a bounded claim, such as version, host, content revision, artifact digest, method IDs, keyed tags, result category, or sanitized timing. They must not include prompts, transcripts, credentials, workspace paths, or raw model reasoning.

## Claim rules

1. Name the exact host surface and version when material.
2. State architecture and operating system for native package claims.
3. Distinguish package presence, activation, hook delivery, grounding receipt, cleanup, and answer quality.
4. Preserve unknown and unavailable states; never convert missing evidence to success.
5. Link a reproducible procedure or sanitized receipt for significant claims.
6. Keep observed results separate from inference.
7. Do not generalize beyond the tested matrix.
8. Treat draft PR results as provisional until merged and released.

## What current evidence does not prove

- The grounding receipt does not prove semantic understanding of every artifact byte.
- Installed-file hashes detect damage or local change but do not authenticate a manifest replaced by the same attacker.
- A successful Claude Code probe does not prove behavior in Claude Chat, Cowork, or Codex.
- A successful Codex package test does not prove per-prompt hook delivery before the user approves hooks.
- Selector success does not prove the final answer is better.
- AI-assisted adjudication is not automatically human gold, held-out ground truth, or causal evidence of answer-quality improvement.

## Evaluation records

Evaluation work should preserve:

- immutable or checksummed inputs;
- the evaluation protocol and decision schema;
- blinded labels where required;
- independent judgments and substantive disagreements;
- provenance for amendments and synthesis;
- explicit categories such as retain, relabel, or multiple valid outcomes;
- a clear boundary between provisional development policy and confirmation-grade evaluation.

Revealing treatment identity is a separate, irreversible step in a blind evaluation and should occur only after all intended judgments are saved and the reveal is explicitly authorized.

## Repository evidence index

- [Clean-machine acceptance](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/clean-machine-acceptance.md)
- [Claude selector authenticated probe](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/real-claude-selector.md)
- [Claude structured-output reliability](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-structured-output-reliability.md)
- [Claude payload receipts](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-payload-receipts.md)
- [Claude hook timing](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-hook-timing.md)
- [Claude Desktop live probe](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-desktop-live-probe.md)
- [Claude Cowork live probe](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-cowork-live-probe.md)
- [Claude Chat upload probe](https://github.com/ParkerHwang/OpenSocrates/blob/main/docs/claude-chat-upload-probe.md)

## Adding new evidence

A new evidence document should state the question, environment, immutable input or procedure, expected pass criteria, observed result, privacy review, limitations, and reproduction command. Commit reproducible procedures and sanitized receipts under `docs/`; do not use a Wiki revision as the sole record for release-critical evidence.

## Related material

- [[Architecture]]
- [[Development-and-Release-Workflow]]
- [[Host-Support-and-Installation]]
