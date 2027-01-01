# 0009. Minimum Symfony patch releases follow security advisories

- Status: proposed
- Date: 2027-01-01

## Context
ADR-0005 supports Symfony `^7.4 || ^8.1`, which also admits patch releases with known security advisories. In December
2026 these covered `symfony/config`, `symfony/http-client` and `symfony/http-kernel`, which the bundle requires directly.
The bundle sends API keys through `symfony/http-client`, including its `Psr18Client`.

Alternatives:
- Keep the constraints and rely on `composer audit` in the application: no effort, but the bundle keeps declaring
  vulnerable versions as supported.
- `conflict` with the vulnerable versions, indirect dependencies included: a list that must be maintained for packages
  the bundle does not use itself.

## Decision
- The supported minors stay those of ADR-0005, which this decision refines and does not supersede.
- When an advisory affects a Symfony component listed in `require`, its constraint is raised to the first fixed patch
  release of every supported minor, in a patch release of the bundle. Affected `require-dev` packages follow.
- Affected components share one constraint, currently `^7.4.27 || ~8.1.15 || ^8.2.2`. `~8.1.15` keeps 8.2.0 and 8.2.1,
  which are vulnerable, out. Components without advisories keep `^7.4 || ^8.1`.
- Indirect dependencies are not constrained.

## Consequences
- Installing or updating the bundle cannot select a vulnerable version of these components.
- Applications pinned to an older patch release must update Symfony first.
- The constraints need a review when Symfony publishes advisories; `composer audit` is part of the release checklist.
