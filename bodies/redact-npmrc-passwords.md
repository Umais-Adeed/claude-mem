## Symptom
`cat ~/.npmrc` hides `:_authToken=…` but stores the two older login forms readable: `//registry/:_password=<base64>` and `_auth=<base64 of user:password>`. Artifactory, Nexus and Azure Artifacts tell people to use these.

## Cause
`npmrc_auth_token` looks for `:_authToken` only.

## Fix
Add a built-in pattern for `_password=` and `_auth=` at the start of a line or after the registry path. The value has to be the rest of the line and look like base64, so `${NPM_PASSWORD}` and code such as `_auth = undefined` stay. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-npmrc-password.test.ts` covers the three forms and five lines that are kept. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
