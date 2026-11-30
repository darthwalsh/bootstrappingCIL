# runtime-matrix

Blocked by: [modern-dotnet-pin](modern-dotnet-pin.md)

Make the runtime that executes output an explicit test parameter, instead of `if (Get-Command cmd)`.

| Runtime | Run command | Setup |
|---|---|---|
| modern | `dotnet <exe>` | write `runtimeconfig.json` |
| framework | `<exe>` (Windows only) | none |
| mono | `mono <exe>` | none |

A missing runtime that the OS requires fails the run.

Pros:
- Matches the policy: runtime is the dimension, OS never selects it.
- Replaces `Get-Description` (reads Pester's private `$____Pester.CurrentBlock.Name`) as state.

Cons:
- Compiler stages are executables too, so compile and run both go through the runtime; decide if they share one.
- Mono and Framework behavior on bscil output hasn't been tried.
- If [python-rewrite](python-rewrite.md) is chosen this is done there instead.
