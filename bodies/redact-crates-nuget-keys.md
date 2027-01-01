## Symptom
npm, PyPI, RubyGems and Docker tokens are redacted, but publishing tokens for the Rust and .NET registries are stored readable. They appear in `cargo login <token>`, `~/.cargo/credentials.toml` and `dotnet nuget push --api-key <key>`.

## Cause
No built-in pattern knows the `cio…` and `oy2…` formats.

## Fix
Add a pattern for each: `cio` + 32 characters, as the crates.io source generates it, and `oy2` + 43, as Nosey Parker has it. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-registry-keys.test.ts` and the two parity lists. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
