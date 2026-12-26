# Contributor guidance

This guidance is advisory; existing review and CI checks remain authoritative.

- Before changing externally observable behavior, propose the affected rule and concrete positive
  and negative acceptance examples in the same PR before implementation. Ask the capability owner
  to resolve ambiguity; do not treat code or tests alone as approval.
- In that PR, record affected owners and revision/version pins, verification performed, gaps and
  unverified cases, then synchronize the capability specification and relevant user or operations
  documentation. For an internal-only change, explain why observable behavior is unchanged and
  identify regression evidence.
- Keep Azure capability contracts here; link to Agent Tool Platform for shared transport,
  authentication and runtime contracts. Do not duplicate schemas or claim live Azure behavior from
  fixtures or mocks.
- Use synthetic examples only. Do not access live providers, credentials or external environments
  for documentation or offline tests.

See the [capability specification](docs/capability-specification.md) and
[pull request template](.github/PULL_REQUEST_TEMPLATE.md).
