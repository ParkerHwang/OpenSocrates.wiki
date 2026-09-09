# Roadmap

This page communicates direction, not a release promise. The GitHub Project, open issues, pull requests, and tagged releases are the source of truth for execution status.

## Current stable baseline

OpenSocrates 1.3.1 provides:

- 48 authored reasoning systems;
- one user-facing Claude entry;
- agent-directed retrieval at changing judgment points;
- complete EN/KO methods and presentation-only Guided rules;
- coordinated lifecycle management across six host packages;
- bounded multi-line JSON input and persistent NDJSON decisions;
- platform immutability checks for new release publication;
- checksum and installed-inventory diagnostics;
- opt-in automatic updates on Apple-silicon macOS;
- no OpenSocrates backend, telemetry, or API key.

See [Releases](https://github.com/ParkerHwang/OpenSocrates/releases) for the exact current stable version and assets.

## Historical v1.2 development themes

The following paragraphs preserve earlier proposal context. They are not current
draft status; consult merged PR #88 and the v1.3.1 release record for shipped scope.

### Question-led interventions

Active draft work adds three authored teacher questions in English and Korean for each reasoning method, placing those questions before the complete grounded procedure. The intended outcome is to lead an intervention with useful inquiry while retaining full method content and existing grounding, artifact, and hook-budget constraints.

Tracking PR: [#68, feat: lead interventions with teacher questions](https://github.com/ParkerHwang/OpenSocrates/pull/68)

### Provenance-preserving adjudication

Active draft work freezes bilingual adjudication packets for a historical issue result set, preserves independent reviews and substantive disagreements, and publishes a maintainer-authorized provisional development policy with deterministic validation.

The records are provisional AI-assisted development adjudication. They are not human gold, final held-out labels, or evidence that answer quality improved.

Tracking PR: [#69, eval: finalize provisional v1.2 adjudication](https://github.com/ParkerHwang/OpenSocrates/pull/69)

## Ongoing priorities

1. **Grounding integrity**  
   Keep full selected procedures readable and verify the strongest claim each host surface can support without overstating semantic grounding.

2. **Host truthfulness**  
   Capture live, versioned receipts for each claimed surface, especially Codex hook delivery, and retain `unknown` where evidence is missing.

3. **Transactional lifecycle**  
   Preserve all-host preflight, staging, activation, rollback, desired-state reconciliation, and clean removal across updates.

4. **Privacy and cleanup**  
   Keep raw prompts, transcripts, credentials, workspace content, and selector reasoning out of OpenSocrates records; test cleanup after normal and missing lifecycle events.

5. **Reproducible content**  
   Maintain canonical authored sources, bilingual alignment, deterministic generation, schema validation, and bounded hook payloads.

6. **Evaluation rigor**  
   Separate provisional development policy from confirmation-grade evaluation; preserve blinded judgments, disagreements, provenance, and explicit claim boundaries.

7. **Portability**  
   Treat platforms beyond the shipped Apple-silicon macOS native boundary as future work until launchers, packages, tests, and live evidence exist.

## Candidate future work

Candidate work must be converted into an issue with acceptance criteria before it is treated as scheduled:

- capture a privacy-safe live Codex hook-delivery receipt;
- expand clean-machine matrices across supported host versions;
- measure question-led intervention quality without conflating engagement with answer quality;
- design confirmation-grade held-out evaluation after provisional adjudication;
- evaluate portable launcher/runtime packaging for additional operating systems and architectures;
- improve contributor onboarding without duplicating authoritative README and repository docs.

## Release gates

A roadmap item does not graduate to stable support until:

- implementation and generated content are complete;
- repository checks pass;
- security, privacy, rollback, and cleanup boundaries are reviewed;
- required authenticated or clean-machine evidence exists;
- user-facing support claims match that evidence;
- the pull request is reviewed and merged;
- a tagged release publishes the corresponding assets and documentation.

## Follow progress

- [Open issues](https://github.com/ParkerHwang/OpenSocrates/issues)
- [Pull requests](https://github.com/ParkerHwang/OpenSocrates/pulls)
- [Releases](https://github.com/ParkerHwang/OpenSocrates/releases)
- [OpenSocrates Development project](https://github.com/ParkerHwang/OpenSocrates/projects)
- [[Development-and-Release-Workflow]]
