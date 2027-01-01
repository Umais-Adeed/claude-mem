## Symptom
Memories added to a prompt carry the UTC day. For a person in Los Angeles, work saved at 8:30 PM on October 4 is given to the model as `(2026-10-05)`, a day that hasn't started. The timeline and search results show the same memory on October 4, so "what did we do yesterday?" gets two answers.

## Cause
`/api/context/semantic` cut the first ten characters of the stored UTC timestamp, in both of its formats.

## Fix
Format the local day, still as `YYYY-MM-DD`.

## Tests
A new case in `tests/worker/http/routes/search-routes-semantic-platform.test.ts` renders both formats in the Los Angeles time zone. It fails on main and passes here. The shared fixture moved from midnight to noon UTC so the other cases pass in any zone.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
