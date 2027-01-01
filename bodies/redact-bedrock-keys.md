## Symptom
With default settings, an Amazon Bedrock API key printed by `env`, a `.env` file or a config is stored readable. This covers both the long-term form (`ABSK…`) and the short-term form (`bedrock-api-key-…`). Claude Code itself reads this key from `AWS_BEARER_TOKEN_BEDROCK`, so it is often in the environment of a captured session.

## Cause
No built-in pattern knows these keys, and the generic patterns are opt-in.

## Fix
Add one built-in pattern with the formats Gitleaks uses, to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-bedrock-keys.test.ts` and the two parity lists. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
