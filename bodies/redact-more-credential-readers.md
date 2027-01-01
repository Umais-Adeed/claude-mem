## Symptom
`doppler secrets get`, `op read` and `heroku config` have their output hidden, because the printed secret has no name or prefix that a pattern could see. The same commands of other tools are stored as printed: `infisical secrets get`, `railway variables`, `netlify env:get`, `firebase functions:secrets:access`, `chamber read`, `dotenvx get`, `pulumi … --show-secrets`, `keyring get` and `rbw get`.

## Cause
`CREDENTIAL_READER_COMMANDS` does not list them.

## Fix
Add them, each limited to the forms that print values, as checked in the tools' docs and sources. Commands that set, delete or only list names (`railway variable set`, `netlify env:list`, `chamber list`) keep their output. The docs list is extended.

## Tests
`tests/utils/redaction-more-credential-readers.test.ts` has 16 commands that are hidden, 15 that are kept, and a speed check on long repeated lines. The 16 fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
