## Symptom
`smart_outline` on a `Cargo.toml` lists the dependencies table as `[dependencies] serde =`. Any TOML table whose first entry holds an inline table (`{ … }`) gets that entry's key glued to its header.

## Cause
TOML used the signature fallback for braced languages, which reads on until the first `{`.

## Fix
End the signature at the closing `]` or `]]` of the header, with the same `@sig_end` capture that Python, Ruby and Lua use.

## Tests
`tests/services/smart-file-read/toml-table-signatures.test.ts` fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
