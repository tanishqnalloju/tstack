---
name: tstack-architect
description: "Sketch interfaces, types, and module layout before implementation, and flag decisions that would lock in the wrong shape. Use for non-trivial new code or refactors."
---

# tstack-architect

Borrowed from: pstack `architect`, `principle-model-the-domain`, `principle-boundary-discipline`, `principle-exhaust-the-design-space`; gstack `plan-eng-review`.

## Output
`ARCHITECTURE.md` section (or `.tstack/ARCH.md`) plus stub files with signatures only.

## Steps
1. **Model the domain.** List the nouns and their invariants. Make illegal states unrepresentable in types where the language allows.
2. **Draw boundaries.** Modules, who owns what data, what crosses each boundary. Validate at the edge, trust inside.
3. **Explore the design space.** Write two or three shapes in a few lines each. Pick one and state the reason and what it costs.
4. **Write signatures.** Create files with types, function signatures, and `TODO` bodies. Compile or typecheck them.
5. **Lock-in check.** Mark decisions that are expensive to reverse (data formats, public APIs, schemas). These need the user's eye or a stated reason.
6. **Stay in the loop.** As units implement the stubs, check the shape still holds. If a unit fights the design, stop and revise the architecture, not the unit.

## Rules
- Subtract before you add: prefer deleting or reusing over a new module.
- Diagrams are optional; signatures that compile are not.
- Record each architecture decision as one LEDGER.md row with type `decision`.
