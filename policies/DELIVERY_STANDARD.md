# Delivery standard

**Status:** baseline for explicit adoption  
**Scope:** human and automated contributions

## 1. Scope and development

Establish the authorized outcome, relevant existing behavior and observable acceptance criteria. Keep changes focused and reviewable; record a work reference when assigned. Preserve existing contracts and attribution unless a change is approved. Use an appropriate plan for complex or risky work; no prescribed development sequence or tool is required.

## 2. Risk-based verification

| Risk | Typical evidence |
| --- | --- |
| Low | Focused documentation, configuration or other nonbehavioral checks; explain omitted runtime checks. |
| Medium | Relevant normal, negative and regression tests; compatibility and integration checks as applicable. |
| High | Deeper analysis of affected security, permission, data, concurrency, recovery, migration or release boundaries; targeted adverse-case tests, mitigation and rollback, specialist review when applicable. |

Classify by actual impact, not file count. Treat uncertainty conservatively until assessed. Record the tested revision, relevant base, environment, commands and observed results. Use PASS, FAIL, NOT_RUN, SKIPPED, BLOCKED or INCONCLUSIVE as appropriate. Only actual successful checks count as PASS. Evidence must correspond to the change being accepted; distinguish mocks, offline checks and real execution.

## 3. Independent review and acceptance

Follow local required CI and independent review gates. Review the exact relevant head after configured required checks, including affected contracts, callers, failure paths and test quality. Do not repeatedly request the same review on an unchanged revision. Select reviewers and tools locally; review completion is not approval or proof of correctness.

Report substantiated introduced findings with location, severity, causal scenario, impact and focused correction; suggest regression coverage where relevant. Use P0 (critical), P1 (high), P2 (material), P3 (minor actionable), calibrated to actual impact. Report reviewed revision, scope and material coverage limits. Avoid cosmetic, duplicate or speculative findings. Resolve material findings or document authorized risk acceptance where permissible. Reverify changed behavior and refresh review on a changed head as required.

No self-approval or bypass of enforced checks. Absent or unavailable required evidence is not a pass; escalate to the authorized maintainer for a documented resolution or permitted exception. Exceptions do not override branch rules or access controls.

## 4. Evidence and handoff

PRs summarize intent, scope, acceptance, actual verification, residual risk and relevant compatibility or release impact. Mark nonapplicable items with a reason. Keep restricted evidence in the appropriate private system; use public-safe references and summaries externally. Preserve relevant commit, review and acceptance traceability. Post-merge checks and work closure follow local acceptance rules; merging a partial change does not close a broader work package.

### Public metadata boundary

For public repositories, use descriptive, public-safe branch names (for example, `docs/platform-verification` or `fix/session-recovery`). Do not encode private issue or work-item identifiers, private repository references, internal planning labels, or restricted information in public-facing metadata. Public issue identifiers may be used when they refer to an actual public work item and local policy permits it.

Before pushing or publishing, inspect the outgoing branch/ref name, commit messages, changed files and other outgoing content. Before opening or updating a PR or publishing verification evidence, inspect its title, body, comments, review replies, links, check summaries, CI logs and artifacts as applicable. Do not publish if the material is not public-safe; sanitize it or escalate privately. Configure verification to avoid emitting restricted material in the first place. Keep private issue-to-public PR and commit mappings in the authorized private system, not in public metadata.

If restricted metadata has already been published, report it privately and assess its sensitivity and exposure. Do not assume branch deletion or renaming removes historical references; avoid rewriting shared history or disrupting existing PRs without maintainer authorization. Follow the applicable incident process for exposed secrets or sensitive content.

## 5. Release and change control

Merge does not itself authorize a release, deployment, version change or new cost. Follow local release authorization and verify applicable artifacts, installation, compatibility, security, provenance and rollback. Do not claim unsupported platform or feature coverage.

Keep enforcement, workflow configuration and detailed evidence schemas local. This standard defines minimum outcomes, not certification or a new permission grant.
