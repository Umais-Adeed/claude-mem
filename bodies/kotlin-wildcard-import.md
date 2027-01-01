## Symptom
When a Kotlin file's last import is a wildcard, `smart_outline` adds the doc comment of the first declaration to it: `import kotlin.math.* /** Draws shapes. */`. A long license or KDoc block there fills the whole import entry.

## Cause
The grammar ends a wildcard import after any comment that follows it.

## Fix
Cut a Kotlin import at the first comment. An import can't contain one.

## Tests
`tests/services/smart-file-read/kotlin-wildcard-imports.test.ts` fails on main and passes here. It also checks that the class keeps its doc comment.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
