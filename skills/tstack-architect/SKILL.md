---
name: tstack-architect
description: "Sketch interfaces, types, and module layout before implementation, and flag decisions that would lock in the wrong shape. Use for non-trivial new code or refactors."
---

# tstack-architect

Borrowed from pstack `architect`, `principle-model-the-domain`, `principle-boundary-discipline`, and `principle-exhaust-the-design-space`, and from gstack `plan-eng-review`.

## Output
Write an `ARCHITECTURE.md` section (or `.tstack/ARCH.md`), plus stub files that contain signatures only.

## Steps
1. **Model the domain.** List the nouns and their invariants. Where the language allows, make illegal states unrepresentable in types.
2. **Draw boundaries.** Name the modules, who owns what data, and what crosses each boundary. Validate at the edge, and trust inside.
3. **Explore the design space.** Write two or three shapes in a few lines each. Pick one, and state the reason and what it costs.
4. **Write signatures.** Create files with types, function signatures, and `TODO` bodies. Compile or typecheck them.
5. **Lock-in check.** Mark decisions that are expensive to reverse, such as data formats, public APIs, and schemas. Choosing a design system or component library is one of these. Record whether it needs a framework, its license, where its releases are announced, and the pinned version. Each one needs the user's eye or a stated reason.
6. **Stay in the loop.** As units implement the stubs, check that the shape still holds. If a unit fights the design, stop and revise the architecture, not the unit.

## Rules
- Subtract before you add. Prefer deleting or reusing over adding a new module.
- For UI, reuse the project's existing tokens and components before adding new ones. Version the tokens. Don't copy proprietary assets or code.
- Diagrams are optional, but signatures that compile are not.
- Record each architecture decision as one LEDGER.md row with type `decision`.
