# runtime-digest-sync Specification

## Purpose
TBD - created by archiving change stabilize-revision-master-runtime-digest-and-stage-6-export-path. Update Purpose after archive.
## Requirements
### Requirement: Runtime digest must track SKILL summary

The repository MUST treat `revision-master/assets/runtime/skill-runtime-digest.md` as a compressed summary of `revision-master/SKILL.md`, and maintenance guidance for keeping them aligned MUST live in the repository root `AGENTS.md`.

#### Scenario: Updating SKILL requires digest review

- **WHEN** `revision-master/SKILL.md` is changed
- **THEN** maintainers are instructed by `AGENTS.md` to review and update `revision-master/assets/runtime/skill-runtime-digest.md`
- **AND** the digest remains a compressed execution summary rather than an independent rule source

