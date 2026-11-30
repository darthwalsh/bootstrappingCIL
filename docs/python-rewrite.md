# python-rewrite

Blocked by: decision, not another task. Supersedes [pester-binary-safe-io](pester-binary-safe-io.md); [runtime-matrix](runtime-matrix.md) would be built here instead.

Rewrite `test/bscil.Tests.ps1` as pytest.

```python
subprocess.run([*runtime.prefix, compiler], stdin=open(src, "rb"), stdout=open(out, "wb"), check=True)
```

Pros:
- Binary-safe pipes, one code path on every OS.
- Parametrize over runtimes; fixtures replace `$script:compilers`; runtime shows in test names.
- No dependence on Pester private API or the 5.4.x pin.

Cons:
- Adds Python to a repo that is C#, PowerShell, and CIL; not verified that AppVeyor images have it.
- CI result upload changes from NUnit XML to JUnit (AppVeyor docs to confirm).
- PEVerify still needs a Windows-only wrapper.
- Loses `Describe` nesting.

Decide after [runtime-matrix](runtime-matrix.md)'s design is clear; the runtime table and disabled-block work are language-independent.
