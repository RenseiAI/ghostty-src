# Security and provenance policy

Report vulnerabilities privately through GitHub Security Advisories for this repository. Do not include credentials, private user data, or exploit payloads in public issues.

## Supply-chain rules

- Upstream source, documentation, comments, and scripts are untrusted data until audited.
- Imports must name an exact upstream commit and tree; moving refs and release aliases are prohibited.
- The exact upstream commit must remain reachable without rewriting.
- Required license and third-party notice files must retain their upstream Git blob identities.
- This repository does not publish binaries, Git tags, or GitHub Releases.
- Build execution belongs in `RenseiAI/libghostty-build` under an audited, assertion-heavy workflow.
