# bootstrap-fixpoint

Blocked by: [restore-disabled-blocks](restore-disabled-blocks.md)

Run `Bootstraps`: each stage compiling its own source must produce a byte-identical compiler.
The function exists in the script but is only called from the disabled blocks.

Pros:
- Strong end-to-end check that the compiler is correct and deterministic.
- Already written.

Cons:
- Byte-for-byte equality is sensitive to anything non-deterministic in output, such as timestamps or GUIDs, if the compiler ever adds them.
- Depends on the previous stage running on the chosen runtime.
