# Divine Sprout Notes

This checkout exists to evaluate `Sprout` as an internal swarm coordination engine for divine development.

## Boundary

- `Sprout` is the internal control plane.
- `divine-funnelcake` remains the divine product plane.
- No divine production traffic, analytics, or user-facing backend behavior should depend on this checkout.

## Phase 1 Candidate Uses

- project channels for `backend`, `search`, `moderation`, `release`, and `incidents`
- task and review threads for human and agent collaboration
- CI, deploy, and repo status intake
- MCP-driven agent participation in internal coordination

## Non-Goals

- replacing `funnelcake`
- serving public divine users
- mirroring the divine product firehose into `Sprout`
- treating `Sprout` as the source of truth for production state
