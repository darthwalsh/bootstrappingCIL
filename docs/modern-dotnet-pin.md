# modern-dotnet-pin

Blocked by: none

Move the `runtimeconfig.json` generated in `bscil.Tests.ps1` (`7.0.0`) and `test/bscilN/Tests.csproj` (`net7.0`) to the latest supported .NET major (currently 10).
Policy is latest only, so bump each time a new major ships.

Pros:
- .NET 7 isn't installed on the dev machine, and a `7.0.0` runtimeconfig doesn't roll forward to 8+, so the non-Windows path likely fails today (not run).
- Unblocks restoring the disabled blocks on macOS.

Cons:
- The version lives in two places (script and csproj); a bump can miss one.
- `Tests.csproj` uses MSTest 2.2.10 and `Microsoft.NET.Test.Sdk` 17.3.2, which may need upgrading on net10.
- bscil's emitted exes reference older core assemblies; not checked whether they run under a 10 runtimeconfig.

Open: read the version from one place, or hardcode in both?
