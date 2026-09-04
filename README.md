# idp-rotation-rehearsal

Test scaffolding that simulates an IdP's SAML metadata endpoint for Okta
certificate-rotation drills. `metadata.xml` is served raw from this repo and
currently advertises cert 1 as the signing key; swapping in the contents of
`cert-2.b64` or `cert-3.b64` simulates a rotation.

Everything here is throwaway and self-signed. The entityID
(`https://rehearsal-idp.invalid`) is deliberately unresolvable. **These certs
are not trusted by anything and must never be used outside a drill.**

The matching private keys are **not** in this repo (`*.pem` is gitignored).
Only the public certificate halves (`cert-*.b64`) are published.

## SHA-256 fingerprints

| Cert | Subject | SHA-256 fingerprint |
| --- | --- | --- |
| `cert-1.b64` | `CN=rehearsal-idp-1` | `6F:2A:F7:D3:45:E8:F6:53:C7:3F:E1:9A:AB:26:66:2A:EF:10:89:AC:6E:12:00:42:8B:AE:BD:DA:59:F4:9E:42` |
| `cert-2.b64` | `CN=rehearsal-idp-2` | `E3:60:4C:BE:04:38:97:E8:9E:F7:9A:42:92:A8:BE:5F:A6:98:55:44:15:3A:98:2B:DC:5C:C7:59:C1:0A:F8:A7` |
| `cert-3.b64` | `CN=rehearsal-idp-3` | `37:4F:EC:C2:9A:27:9D:91:EB:CA:D4:61:8D:83:1E:EA:09:59:18:EB:F0:0F:57:B1:55:E8:CF:71:D7:03:BA:16` |

## Files

- `metadata.xml` — SAML 2.0 IdP metadata, signing key = cert 1
- `cert-1.b64`, `cert-2.b64`, `cert-3.b64` — single-line base64 DER bodies
