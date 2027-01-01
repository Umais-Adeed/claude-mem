## Symptom
Edits that Hermes makes with its `patch` tool leave the observation's modified files empty, so searching by file and the file timeline miss them. When a Hermes `write_file` call fails, its path is recorded as modified anyway.

## Cause
`patch` is not in the worker's lists of editing tools. Hermes reports a failure as JSON text with an `error` field, and the plugin sent that text on without the `is_error` mark the worker looks for.

## Fix
The plugin now sends a failed call as `{"is_error": true, "error": …}`, as the OpenClaw plugin does. The worker reads `patch` in both of its modes: one file in `path`, or several in the patch text. A terminal command that only exits with a non-zero code is not marked.

## Tests
A new case in `tests/hermes/test_claude_mem_provider.py` and `tests/worker/agents/response-processor-hermes-patch.test.ts`. Both fail on main and pass here. The result shapes come from the `hermes-agent` 0.19.0 package.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
