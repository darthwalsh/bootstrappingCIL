# cross-runtime-chain

Blocked by: [runtime-matrix](runtime-matrix.md), [bootstrap-fixpoint](bootstrap-fixpoint.md)

Build the `bscil0` to `bscilN` chain once per runtime, then assert each runtime's stage outputs are byte-identical to the others.

Pros:
- Cheap extra oracle: a runtime-dependent compiler bug shows as a diff.
- Falls out of the fixpoint check plus the runtime parameter.

Cons:
- Not discussed before; it is a suggestion.
- Triples compile time (up to three runtimes on Windows).
- If one runtime legitimately differs, such as padding differences, the comparison needs an allowlist.
