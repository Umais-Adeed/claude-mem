## Symptom
`gh pr -R acme/web merge 3`, `gh api -XDELETE …`, `gh api --method=PATCH …`, `gh release upload …`, `gh workflow run deploy.yml` and `gh secret set …` are treated as read-only commands. With write triage on, such an event can be dropped as low-value, so a merge or a deploy leaves no memory. `gh pr merge 3` is kept.

## Cause
The check looks for the action in the second word only, accepts only `-X` followed by a space, and knows four command groups.

## Fix
Skip `-R`/`--repo` when finding the two command words, read joined and `=` forms of the method, and add the write actions of `release upload`, `workflow`, `run`, `label`, `gist`, `secret` and `variable`.

## Tests
New cases in `tests/worker/write-triage-rules.test.ts` fail on main and pass here. Listing and viewing commands stay eligible for triage.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
