# RejenttAI shared standards

This repository defines the minimum public engineering and community standards for RejenttAI. Its purpose is consistency without unnecessary coupling: standardize principles and outcomes, not implementation methods.

## Start here

| Document | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Shared principles for human and automated contributors |
| [Repository standard](policies/REPOSITORY_STANDARD.md) | Minimum repository governance and adoption |
| [Delivery standard](policies/DELIVERY_STANDARD.md) | Development, verification, independent review and acceptance |
| [Automation policy](AUTOMATION_POLICY.md) | PR-only governance notifications and authorization boundaries |
| [Contributing](CONTRIBUTING.md) | Public contribution guidance |
| [Security](SECURITY.md) | Private vulnerability reporting |
| [Code of conduct](CODE_OF_CONDUCT.md) | Community behavior |
| [Pull request template](PULL_REQUEST_TEMPLATE.md) | Default delivery summary |
| [Engineering issue templates](templates/ISSUE_TEMPLATE/README.md) | Optional local planning templates |

## Scope and adoption

GitHub uses supported community health files from this public repository as defaults where eligible repositories lack their own files. Local templates and community files take precedence under GitHub's documented lookup rules. See [GitHub's default community health file documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

AGENTS.md, the policies and engineering templates are references, not automatically inherited or enforced rules. Adopt them explicitly through a reviewed repository-local declaration. The contributor, repository and delivery standards may use dynamic adoption of this repository's `main` as described in the [repository standard](policies/REPOSITORY_STANDARD.md), or a fixed approved revision or versioned copy. Dynamic adopters resolve and read one immutable snapshot per work item, record the SHA and reconcile changes before delivery. Governance automation policy and configuration remain subject to their separate pinned adoption requirements. When copying AGENTS.md, also copy the matching policies/DELIVERY_STANDARD.md at the referenced relative path, or replace that link with a commit-pinned URL to the approved delivery standard. Verify that the adopting repository can resolve the reference and preserve its local instructions. Keep product-specific architecture, tools, testing, ownership, permissions, CI, planning, release and licensing decisions local. Preserve existing protections; reconcile conflicts with maintainers before adoption.

Changes to shared standards require review in this repository. Changes to other repositories, their settings or their enforcement mechanisms require separately authorized adoption. No automation, new costs, cross-repository permissions or release authority are implied.

Only public-safe material belongs here. Internal planning, credentials, restricted evidence and undisclosed vulnerabilities remain in authorized private systems.

## License

The contents of this repository are licensed under [Apache-2.0](LICENSE). Other repositories retain their own licenses.
