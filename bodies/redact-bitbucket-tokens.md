## Symptom
Bitbucket repository, project and workspace access tokens (`ATCTT3…`) and app passwords (`ATBB…`) are stored readable when a session prints them, for example from a `.env` file or a pipeline variable.

## Cause
`atlassian_token` covers only `ATATT3`, the Jira and Confluence user tokens. Bitbucket uses its own prefixes.

## Fix
Add a built-in pattern with the formats TruffleHog and Nosey Parker use, to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-bitbucket-token.test.ts` and the two parity lists. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
