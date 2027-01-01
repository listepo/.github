# AGENTS.md

These mandatory architecture and reuse rules apply to projects owned by listepo.
More-specific project instructions may strengthen these requirements, not silently waive them.

## Mandatory architecture and reuse

Decompose code into cohesive responsibilities and appropriate packages or modules. Keep
third-party runtime implementations behind adapters with project-owned public contracts and
types; avoid god modules and duplicate behavior. Keep abstractions proportionate.

Before creating reusable code, search authorized implementations across the owner's personal
repositories and all accessible owned organizations, then evaluate suitable external options.
Reuse a compatible canonical implementation; if none is suitable and the scope is clear,
implement a new module and extract reusable behavior when appropriate. Ask the owner when
a material choice or approval is uncertain. Test the boundaries and record material decisions.

Follow the full [architecture boundaries and reuse][architecture-policy] rule
for every project.

Follow the affected repository's existing verification, contribution and authorization
requirements. Do not infer permissions to access restricted repositories, disclose private data
or publish a new package from these rules.

[architecture-policy]: https://github.com/pyrlyn/.github/blob/main/docs/architecture-boundaries.md
