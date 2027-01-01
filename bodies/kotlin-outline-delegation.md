## Symptom
For `class Cache(store: Store) : Store by store { … }`, `smart_outline` shows the whole class body as the signature, cut at 200 characters. Secondary constructors are missing, along with anything after the first one on some classes.

## Cause
The bundled Kotlin grammar reads `store { … }` as a call with a trailing lambda, so the class has no body node.

## Fix
Before parsing, replace `by store` with spaces when it ends the header of a class or object, the same way `fun interface` and C++ export macros are handled. Every position stays valid, and names, signatures and unfolded code still come from the original text. Delegated properties (`val x by lazy { … }`) are left alone. A delegate that itself holds braces (`by lazy({ … })`) is not covered.

## Tests
`tests/services/smart-file-read/kotlin-delegation.test.ts` fails on main and passes here. It also covers a delegated property right after a class without a body.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
