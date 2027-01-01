## Symptom
A PHP 8.4 property with `get` or `set` hooks is missing from `smart_outline`, and `smart_unfold` can't find it. The code in the hooks is then invisible to an agent that reads the outline. Computed properties in Kotlin, Swift and Python are listed.

## Cause
The PHP query had no pattern for `property_hook_list`, which the bundled grammar already parses.

## Fix
List a property when it has hooks, on classes, traits and interfaces. Its signature ends before the hooks. Plain properties stay unlisted, as before.

## Tests
`tests/services/smart-file-read/php-property-hooks.test.ts` fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
