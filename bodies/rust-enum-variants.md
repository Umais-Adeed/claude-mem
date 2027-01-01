## Symptom
In `smart_outline`, Rust enum variants that share a line show each other's text and the closing brace. `enum Code { Unit, Byte(u8), Three = 3 }` lists the variant `Byte` as `Byte(u8), Three = 3 }`. A tuple variant written over several lines shows only `Color(`.

## Cause
Variants had no native signature range, so the line-based fallback took the rest of the source line.

## Fix
Read the signature from the variant's own node. A struct variant still ends before its fields, like a struct does.

## Tests
`tests/services/smart-file-read/rust-enum-variants.test.ts` fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
