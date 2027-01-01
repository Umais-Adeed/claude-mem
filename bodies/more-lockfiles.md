## Symptom
A read, edit or `git diff` of `npm-shrinkwrap.json`, `flake.lock`, `Pipfile.lock`, `Podfile.lock`, `deno.lock`, `pubspec.lock`, `mix.lock`, `pdm.lock`, `packages.lock.json`, `Package.resolved` or `.terraform.lock.hcl` goes to the observer with its hashes. These files can be thousands of lines, so they cost observer tokens and crowd out the rest of the tool output. The same content in `package-lock.json` or `Cargo.lock` is replaced by one line.

## Cause
The list of lockfile names covered 11 package managers and missed these.

## Fix
Add them to the list. Only exact file names count, as before.

## Tests
A new case in `tests/worker/payload-sanitizer.test.ts` covers a diff and a read of each name. It fails on main and passes here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
