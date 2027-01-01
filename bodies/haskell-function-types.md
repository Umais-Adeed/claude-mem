## Symptom
`smart_outline` lists a top-level Haskell function by its first equation: `area :: Shape -> Double` with a Haddock comment shows up as `area (Circle r) = pi * r * r`. The type is not shown at all and the comment is lost, so the outline says little about what the function takes or returns. Typeclass methods already show both.

## Cause
A type signature is a separate node above the function. The search for a comment starts at the equation and stops at the signature line.

## Fix
When a signature for the same name is right above a function (blank and comment lines may sit between), use its type and its comment. Functions without one, and grouped signatures such as `a, b :: Int`, keep their equation. Line ranges don't change.

## Tests
`tests/services/smart-file-read/haskell-function-types.test.ts` fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
