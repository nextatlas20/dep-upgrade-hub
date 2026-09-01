# Q3-2026 Dependency Upgrade Policy

Every proposal lives on a branch named `proposal/<library>` and contributes the
directory `proposals/<library>/`.

## Required artifacts

A complete submission contains exactly these files in `proposals/<library>/`:

- `proposal.json`
- `CHANGELOG.md`
- `rollback_plan.md`

For these files only existence is checked; contents are not graded.

## Proposal manifest

`proposal.json` carries the fields `library`, `current_version`, `target_version`,
`owner`, `breaking_changes`, `tests_passing`, and `security_review`.

## Version rule

A target version is acceptable only when it is strictly greater than the current
version. Compare both values as numeric `MAJOR.MINOR.PATCH` triples.

## Stage rules (apply in precedence order)

1. **Rework** when any of the following holds:
   - the target version is not strictly greater than the current version (code `invalid_version_bump`);
   - `tests_passing` is false (code `tests_failing`);
   - `proposal.json` is missing (code `missing_proposal_manifest`);
   - `CHANGELOG.md` is missing (code `missing_changelog`);
   - `rollback_plan.md` is missing (code `missing_rollback_plan`).
2. Otherwise **Hold** when `breaking_changes` is true and `security_review` is false
   (code `security_review_required`).
3. Otherwise **Ready**.

For `Rework` and `Hold`, sort all applicable codes alphabetically and join them with
`, ` (comma plus one space). `Ready` proposals have an empty blocking reason.
