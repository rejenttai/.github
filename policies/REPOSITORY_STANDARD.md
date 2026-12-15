# Repository standard

**Status:** baseline for explicit adoption  
**Scope:** RejenttAI repositories, proportionate to purpose and risk

## Minimum expectations

| Area | Expected outcome |
| --- | --- |
| Identity | README identifies purpose, scope, status and relevant entry points. |
| Ownership | An accountable maintainer and an authorized decision path exist. Use local CODEOWNERS when useful. |
| Licensing | Public projects have an explicit approved license and preserve applicable notices and provenance. Private repositories record applicable rights and restrictions. |
| Contributions | Contributors can find local or inherited contribution and community guidance. |
| Security | Contributors can find a functioning private vulnerability reporting route. Sensitive access and changes are controlled. |
| Delivery | Changes are traceable, reviewable and verified under the delivery standard and local controls. |
| Agent guidance | Where agents are used, local instructions identify relevant standards, sources of truth and task-specific checks. |

## Local autonomy

Repositories own architecture, language, tooling, CI, review configuration, branch protections, access, issue handling, release and documentation. No common technology, issue tracker, reviewer vendor, license or deployment mechanism is mandated by this standard.

For paired Engineering/Product repositories, the designated Engineering repository owns internal planning and acceptance records; implementation contributors open focused Product PRs. Use public-safe work references in public artifacts. Other projects retain their own issue and contribution policies.

## Adoption and exceptions

- Adopt shared contributor, repository and delivery standards explicitly through a reviewed local declaration. Use either a fixed approved revision (or reviewed versioned copy) or dynamic adoption of `rejenttai/.github` on `main`. Dynamic adoption authorizes future reviewed changes to these three documents without a local PR for every revision; it does not grant new authority or enable automation.
- For dynamic adoption, resolve the trusted central `main` to a full commit SHA before starting each work item. Read `AGENTS.md`, `policies/REPOSITORY_STANDARD.md` and `policies/DELIVERY_STANDARD.md` at that same SHA, including applicable references. Record the actual loaded revision in existing authorized task or delivery evidence. Before pushing, publishing, or accepting delivery, resolve `main` again; if changed, load the new consistent snapshot and reconcile affected work and evidence before proceeding. If required guidance cannot be resolved or read, or a material conflict remains, report the affected work as blocked and escalate rather than guessing or silently relying on stale guidance. Continue unrelated authorized work where safe.
- Dynamic adoption is limited to these human and agent engineering standards, not governance automation contracts, permissions, remediation allowlists, required checks or settings. Automation adoption remains explicitly pinned by full SHA and version under the automation policy. Preserve stronger local safety and access controls.
- When copying AGENTS.md, preserve its delivery-standard link by including the matching versioned policy at the referenced relative path or replacing the link with a commit-pinned URL. Validate the reference in the adopting repository. A reference does not establish that an agent actually loaded it.
- Record deviations with scope, rationale, approver and a review trigger or expiry when appropriate. Do not waive applicable law, access boundaries or enforced checks.
- Update local rules through the repository's normal review process. Do not overwrite existing files or automate cross-repository updates without authorization.
- Assess actual settings and behavior separately from documentation. A policy file does not configure GitHub or establish compliance.

This standard is a minimum engineering baseline, not a certification or claim of regulatory conformity.
