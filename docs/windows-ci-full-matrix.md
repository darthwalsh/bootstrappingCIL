# windows-ci-full-matrix

Blocked by: [runtime-matrix](runtime-matrix.md)

Windows AppVeyor job runs Modern, Framework, and Mono, with PEVerify.
Proposal: drop the `Ubuntu` image from `appveyor.yml`, since Windows covers the matrix.

Pros:
- Windows is authoritative; PEVerify only runs there.
- Less CI to keep green.

Cons:
- Mono must be installed on the Windows image; not verified.
- Dropping Ubuntu loses the only automated non-Windows signal, and the README badge says "Windows and Ubuntu".
- Not confirmed whether the Ubuntu job passes today.

Open: confirm dropping Ubuntu before removing it.
