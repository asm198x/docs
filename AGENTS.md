# Asm198x docs

> Read [`PRINCIPLES.md`](PRINCIPLES.md) first. [`MANIFESTO.md`](MANIFESTO.md) is why the project exists.

Documentation repo for the Asm198x assembler family. Part of the `asm198x` org
container; see [`../AGENTS.md`](../AGENTS.md) for the org layout and
the 198x family's shared project context (private; not part of this
repository) for the family as a whole.

## Scope

- The declarative **ISA spec format** (the shape consumed by the `isa198x` crate).
- Per-machine **dialect references** (the source-compatible syntax each backend
  targets — see the assembler's
  [`decisions/syntax-stance.md`](../asm198x/decisions/syntax-stance.md)).
- Eventually a docs site.

## Not here

- Hardware facts — those live in the project's private reference library and
  syntheses, governed by the 198x family's decision *Shared Hardware Reference Canon*
  (private; not part of this repository). The library is never cited by path;
  cite the published source by name (title, publisher or author, year, page or
  section).
- The binding architecture decision — the 198x family's decision *Asm198x is a third
  sibling, built on a shared declarative ISA-spec layer* (private; not part of
  this repository).
