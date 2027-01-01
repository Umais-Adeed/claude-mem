## Symptom
My Work shows no commits, branches or pull requests from sessions in Hermes, OpenClaw, Qwen Code, or Kiro on Windows. The commands are recorded, but `git commit`, `git push` and `gh pr create` in them are never turned into work product. The same commands from Claude Code, Codex and Antigravity are listed.

## Cause
Work product is read only from four shell tool names. These hosts record `terminal`, `exec`, `run_shell_command` and `execute_pwsh`. `CLAUDE_MEM_SKIP_BASH_PATTERNS` already knows the last three.

## Fix
Add the four names. Read the output where these hosts put it: `output` inside Hermes's JSON text, and `returnDisplay` for Qwen Code. A Hermes command with a non-zero exit code counts as failed, so a quiet push that failed is not listed. Kiro's `execute_pwsh` uses PowerShell quoting for pull request titles.

## Tests
`tests/worker/work-view/work-product-shell-tools.test.ts` now runs the branch, commit, push and pull request steps through each host's tool name and response shape. These cases fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
