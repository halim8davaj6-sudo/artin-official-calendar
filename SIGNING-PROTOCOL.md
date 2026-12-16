# ARTIN signed calendar package format

This document defines the detached Ed25519 signature used by ARTIN. It does not publish a calendar package by itself.

## Year package path

The app requests:

`calendar/<solarYear>.json`

For example, the 1405 package is expected at `calendar/1405.json`. A package is not considered published until its source data has been checked and its signature has been verified.

## Envelope

Each file is UTF-8 JSON with this shape:

```json
{
  "payload": {
    "solarYear": 1405,
    "revision": "1405-final-ut-calendar-1",
    "revisionNumber": 1,
    "sourceUrl": "https://calendar.ut.ac.ir/...",
    "sourceDocumentSha256": "<64 lowercase hex characters>",
    "days": []
  },
  "sha256": "<64 lowercase hex characters>",
  "signature": "<standard Base64 encoding of a 64-byte Ed25519 signature>"
}
```

The `payload` contains the complete year. The application validates every day, date conversion, weekday, event and official-holiday flag before import.

## Canonical bytes

Both the checksum and signature are calculated over the exact UTF-8 bytes of the canonical JSON representation of `payload` only:

1. Recursively sort object keys in ascending Unicode/code-unit order.
2. Preserve array order.
3. Emit no insignificant whitespace.
4. Encode strings as JSON strings in UTF-8.
5. Do not add a trailing newline.

The SHA-256 field is the lowercase hexadecimal SHA-256 digest of those bytes.

The signature field is standard Base64 of the 64-byte Ed25519 signature over those same canonical bytes. The app verifies the signature against the pinned public key in `signing/calendar-signing-public-key.txt` before importing a downloaded package.

## Key handling

- The private key belongs only to the project owner and must remain offline or in protected local storage.
- Never commit, upload, paste into an issue, or send the private key to another person or service.
- Only the public key may be published.
- A checksum is not a signature and must never be treated as proof of publisher identity.

## Atomic update behavior

ARTIN must reject invalid signatures, invalid checksums, incomplete years, invalid dates, unsupported source URLs, and older/conflicting revisions. It must not replace the currently installed year unless the entire package validates. Personal events and workplace shifts are separate user data and must remain untouched.

## Publication status

The public key and this protocol are published. No signed year package has been released yet. The 1405 source data still requires a complete review against the official University of Tehran PDF before signing and publication.
