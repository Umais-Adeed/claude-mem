## Symptom
`cat ~/.docker/config.json` stores the registry login readable: `"auth": "dXNlcjpwYXNzd29yZA=="` is only `user:password` in base64. Kubernetes image pull secrets have the same shape.

## Cause
Tokens with a known prefix are redacted, but in this file the whole login is base64, so none of those patterns can see it.

## Fix
Add a built-in pattern for the value of a JSON `"auth"` key when it is base64. It needs 12 or more characters and a digit or `=` (or 24 characters), so `"auth": "serviceAccount"` and `"auth": "oauth2"` stay. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-docker-config-auth.test.ts` covers the plain file, the file inside a JSON tool result, and four ordinary `"auth"` values. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
