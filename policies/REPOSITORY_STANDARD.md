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

- Adopt an approved revision by explicit local reference or reviewed versioned copy. When copying AGENTS.md, preserve its delivery-standard link by including the matching versioned policy at the referenced relative path or replacing the link with a commit-pinned URL. Validate the reference in the adopting repository. A reference does not establish that an agent actually loaded it.
- Record deviations with scope, rationale, approver and a review trigger or expiry when appropriate. Do not waive applicable law, access boundaries or enforced checks.
- Update local rules through the repository's normal review process. Do not overwrite existing files or automate cross-repository updates without authorization.
- Assess actual settings and behavior separately from documentation. A policy file does not configure GitHub or establish compliance.

This standard is a minimum engineering baseline, not a certification or claim of regulatory conformity.
