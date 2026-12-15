# BRIK64 Windows installer smoke test

This public CI repository checks the public PowerShell installer's ZIP layout,
SHA-256 rejection, and command launcher on a clean Windows x64 runner. The ZIP
contains a synthetic JavaScript executable and is served only over loopback.
This is not a BRIK64 release, a signature test, or validation of a release binary.
