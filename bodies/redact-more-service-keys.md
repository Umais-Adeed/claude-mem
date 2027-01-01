## Symptom
Secret keys for Dynatrace, Harness, EasyPost and Flutterwave are stored readable when a session prints a `.env` file or a pipeline config.

## Cause
No built-in pattern knows their formats, although each one is fixed: `dt0c01.….…`, `pat.….….…`, `EZAK…`/`EZTK…` and `FLWSECK-…-X`.

## Fix
Add a pattern for each, in the formats Gitleaks and Nosey Parker use. Public Flutterwave keys (`FLWPUBK…`) stay readable, as public keys do elsewhere in the list. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-more-service-keys.test.ts` covers each key and three lookalikes that are kept. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
