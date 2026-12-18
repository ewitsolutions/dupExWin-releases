# Security policy

## Supported versions

Security fixes go into the current release. Older releases are not patched — please update before reporting an issue found on an outdated version.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Write to **support@ewitsolutions.com** with "dupExWin security" in the subject. Useful in a first message:

  * what an attacker could achieve, and what access they would need for it
  * the dupExWin version (Menu → Info, or Shift+F1, shows it)
  * the Windows version
  * a reproduction, if available

Reports are read and answered by a person — there is no ticket system behind this address and no automatic reply, so a day or two of silence means nothing beyond that. Please give us time to ship a fix before making details public.

## Why this matters here in particular

dupExWin deletes files on request, and it is distributed as setup files from this repository. Reports that concern either of those — a path that could delete something the user did not select, or anything touching the integrity of the downloads — are the ones we most want to hear about early.

## Verifying a download

`SHA256SUMS` on the release page lists the digest of every file. In PowerShell:

```
Get-FileHash .\dupExWin-<version>-setup.exe -Algorithm SHA256
```

The printed hash must match the line for that file in `SHA256SUMS`.
