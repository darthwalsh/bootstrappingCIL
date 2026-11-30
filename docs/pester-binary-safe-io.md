# pester-binary-safe-io

Blocked by: none

Replace `cmd /c "compiler < src > out"` (Windows) and `bash -c` (elsewhere) with `Start-Process -RedirectStandardInput -RedirectStandardOutput`.
Origin: a `MAYBE sc -raw` note in the script, since PowerShell destroys binary data in a stream.

Pros:
- One code path on all OSes; no `cmd` versus `bash` split.
- Binary-safe.

Cons:
- `Start-Process` has quirks on argument quoting and exit codes.
- Wasted if [python-rewrite](python-rewrite.md) is chosen.
