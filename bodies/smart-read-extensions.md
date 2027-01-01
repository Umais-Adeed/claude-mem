## Symptom
`smart_outline lib/tasks/db.rake` finds no symbols, and `smart_search` skips the file without saying so. The same happens for `.gemspec` and `.podspec` (Ruby), `.inl`, `.ipp`, `.tpp` and `.ino` (C++ template and Arduino files), `.sbt` (Scala) and `.markdown`.

## Cause
These extensions are missing from the language map and the search list, although the bundled grammars parse them.

## Fix
Add them to both lists and to the table in the docs. `.inc` stays out, because several languages share it.

## Tests
A new case in `tests/services/smart-file-read/language-map.test.ts` fails on main and passes here. The existing case there checks that search scans every mapped extension.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
