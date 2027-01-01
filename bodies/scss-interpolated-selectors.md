## Symptom
`smart_outline` cuts an SCSS rule at its first interpolation. `.btn-#{$name}:hover { … }` is listed with the signature `.btn-#`, and `.#{$prefix}-card` with `.#`. Mixins and functions with an interpolated default are cut the same way. BEM and utility stylesheets use interpolation a lot, so many of their rules look alike.

## Cause
SCSS used the line-based fallback, which ends a signature at the first `{`, and `#{` is one.

## Fix
End the signature where the parsed block starts.

## Tests
`tests/services/smart-file-read/scss-interpolation.test.ts` fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
