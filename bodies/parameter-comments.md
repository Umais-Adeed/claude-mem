## Symptom
When a parameter list spans several lines and has comments, `smart_outline` joins it to one line with the comments inside. `def f(a: int,  # first` / `*args, **kw):` is listed as `def f( a: int,  # first *args, **kw, )`, so every parameter after the comment reads as part of it. All languages with multi-line parameters do this: TypeScript, Go, Rust, Java, C++, PHP, Kotlin, Swift, Ruby, Lua and Zig.

## Cause
A signature is the source range with its line breaks removed. A `//`, `#` or `--` comment ends at the line break that was removed.

## Fix
Capture comments between parameters and blank the line comments before signatures are built. Columns stay valid, block comments stay, and a default value such as `"http://x/#a"` is untouched. `smart_unfold` still returns the source with its comments.

## Tests
`tests/services/smart-file-read/parameter-comments.test.ts` covers 12 languages. Its comment cases fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
