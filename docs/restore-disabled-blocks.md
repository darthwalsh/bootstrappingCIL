# restore-disabled-blocks

Blocked by: [modern-dotnet-pin](modern-dotnet-pin.md)

Re-enable the commented `Describe` blocks for `bscil0`, `bscil1.bscil0`, `bscil1.bscil1`, and `bscil2.bscil1` in `bscil.Tests.ps1`, keeping their coverage, and make them pass on macOS.
They were disabled because they needed to work on macOS.

Pros:
- Brings back the regression coverage for all earlier stages.
- Pairs with the bootstrap fixpoint check.

Cons:
- Unknown how much is broken on macOS beyond the runtime pin.
- `blank.bscil1` and `blank.bscil2` assert exact output length (`0x52CD`); runtime differences could change it.
- Longer run time; `SkipRemainingOnFailure = Run` stops on the first failure.
