## Symptom
The client secret of an Azure app registration is stored readable. It is what `az ad sp create-for-rbac` prints as `"password"`, and what `AZURE_CLIENT_SECRET` holds in `.env` files and CI output.

## Cause
The built-in patterns cover Azure SAS signatures and connection keys, but not client secrets, which have their own recognizable form (`abc8Q~…`).

## Fix
Add a built-in pattern with the format Gitleaks uses, to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-azure-client-secret.test.ts` and the two parity lists. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
