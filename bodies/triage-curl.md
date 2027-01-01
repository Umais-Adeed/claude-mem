## Symptom
`curl -XPOST …`, `curl -sXDELETE …`, `curl --request=PUT …`, `curl --json …` and `curl -sSLo tool.tgz …` are treated as read-only commands. With write triage on, such an event can be dropped as low-value, so the memory of a deploy hook, an API change or a download is lost. `curl -X POST` with a space is kept.

## Cause
The check compares whole arguments with `-X`, `-o` and `-d`. curl lets short options be joined, with the value attached.

## Fix
Read curl's short options letter by letter, stopping at one that takes a value, so a header such as `-Hdo:…` isn't mistaken for data. `--json`, `--data-urlencode`, `--form-string` and `--request=…` count too. `-o /dev/null`, used to ask for a status code, no longer counts as a write.

## Tests
New cases in `tests/worker/write-triage-rules.test.ts` fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
