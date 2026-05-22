---
'wdio-pw-driver': patch
---

Republished via CI for SLSA provenance attestation.

`0.1.0` was bootstrapped via a local `npm publish` to create the package on
the registry (the granular npm token couldn't be scoped to a non-existent
package). Local publishes can't generate provenance — that requires the
GitHub Actions OIDC environment. `0.1.1` is the first version with the green
"Provenance" badge on npmjs.com.

No code changes vs `0.1.0` — same tarball contents, same APIs. Users on
`^0.1.0` will automatically pick this up; nothing to migrate.
