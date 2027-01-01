## Symptom
`cat cosign.key` stores the signing key readable, in the worker's database and everything made from it. PEM keys of other tools are redacted.

## Cause
cosign writes `-----BEGIN ENCRYPTED SIGSTORE PRIVATE KEY-----` (`ENCRYPTED COSIGN PRIVATE KEY` in older versions). `private_key_pem` allows one fixed word before `PRIVATE KEY`, so neither header matches. The Cowork hook and the eve provider already accept any words there.

## Fix
Allow both headers in the pattern and in the separate scan for very long fields.

## Tests
`tests/utils/redaction-cosign-private-key.test.ts` covers both headers: whole, cut before the END line, and in a field over 1 MB. A public key is kept. It fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
