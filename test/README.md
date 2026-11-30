# Testing

Tests compile sample programs with each compiler stage, run the output, and compare stdout.
The dimension that varies is the runtime executing the generated output.

Each `docs/` key below is a planned improvement, with pros, cons, and what blocks it.

## Runtime policy

Runtime is the compatibility dimension, not the OS, and the OS never implicitly selects a runtime.
Modern .NET means the latest supported major version only (currently .NET 10).

| Host OS | Modern .NET (P1) | .NET Framework (P2) | Mono (P2) |
|---|---|---|---|
| Windows | Required | Required | Required |
| macOS | Required | Unsupported | Required |
| Linux | Required | Unsupported | Required |

- A runtime that is required on the current OS but missing is a test setup failure, not a skip.
- Windows CI is the source of truth; PEVerify runs only there.
  macOS and Linux runs cover the reduced matrix.

## Today

Run with `Invoke-Pester` from the repo root, as in the root [README](../README.md#running-tests).
`bscil.Tests.ps1` picks the runtime from the OS: Windows runs the exe directly, other OSes use `dotnet`.

- [x] `ilasm` builds `bscilN`; `bscilN` compiles `AddR.bscilN`; output is run.
- [x] C# unit tests in [`bscilN/`](bscilN/README.md) run against `bscilN` copied to `A.dll`.
- [x] Windows runs PEVerify on every output.
- [ ] Runtime pin and `bscilN/Tests.csproj` still target .NET 7. [`modern-dotnet-pin`](../docs/modern-dotnet-pin.md)
- [ ] `bscil0`, `bscil1`, `bscil2` blocks are commented out. [`restore-disabled-blocks`](../docs/restore-disabled-blocks.md)
- [ ] Bootstrap fixpoint (`Bootstraps`) is only called from disabled blocks. [`bootstrap-fixpoint`](../docs/bootstrap-fixpoint.md)

## North star

- [ ] Runtime is an explicit test parameter. [`runtime-matrix`](../docs/runtime-matrix.md)
- [ ] Binary-safe process I/O on all OSes. [`pester-binary-safe-io`](../docs/pester-binary-safe-io.md) or [`python-rewrite`](../docs/python-rewrite.md)
- [ ] Each runtime builds its own compiler chain; outputs compared across runtimes. [`cross-runtime-chain`](../docs/cross-runtime-chain.md)
- [ ] Windows CI runs all three runtimes. [`windows-ci-full-matrix`](../docs/windows-ci-full-matrix.md)
- [-] ILVerify instead of PEVerify off Windows. WONTFIX for now: Windows CI is authoritative; revisit if it turns out easy.
