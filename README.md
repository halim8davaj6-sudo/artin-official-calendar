# ARTIN Official Calendar Distribution

This **public** repository distributes reviewed calendar data for the ARTIN Android app. The main ARTIN application repository remains private.

## Publication rules

- The authoritative source for Iranian solar-calendar holidays and occasions is the Institute of Geophysics, University of Tehran: <https://calendar.ut.ac.ir/>.
- Every published year must be transcribed or converted from that year's official publication, then independently checked before release.
- A third-party calendar is not an authoritative substitute for the University's publication.
- Do not publish a future year until its official source document is available and reviewed.
- Each package must include its source document URL and SHA-256, a monotonically increasing revision, and a SHA-256 digest of the exact package payload.
- ARTIN must verify a detached **Ed25519 digital signature** using a public key embedded in the app before importing a downloaded package. A checksum alone detects accidental corruption; it does not authenticate the publisher.
- The signing private key must never be committed to this repository. Only public verification material may be included in the app.
- Downloads must be atomic: validate the complete year and signature before replacing an installed year. On any network or validation failure, keep the existing offline calendar and all personal events unchanged.

## Planned distribution layout

```text
manifest.json
calendar/
  1405.json
  1406.json   # only after the official 1406 publication is available and reviewed
signing/
  calendar-signing-public-key.txt
```

The manifest will identify each available year, revision, package path, package digest, source publication URL and source-document digest. The manifest itself will be authenticated with the app-pinned Ed25519 public key.

## Current status

This repository has been created and made public. The distribution protocol and app-side signature verification are being prepared. **No calendar package is published yet, and automatic synchronization is not yet enabled.**

The existing offline calendar in ARTIN remains the fallback until a signed, reviewed package and a verified app update are available.
