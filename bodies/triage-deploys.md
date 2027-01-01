## Symptom
`kubectl apply`, `kubectl delete`, `helm upgrade`, `terraform apply`, `terraform destroy` and `docker-compose up` are treated as read-only commands. With write triage on, such an event can be dropped as low-value, so a change to a cluster or to cloud resources leaves no memory. `docker compose up` is kept.

## Cause
The list of commands that change something has no entry for these tools.

## Fix
Add the words that change something for each tool, read after its global options (`-n web`, `--context prod`, `-chdir=infra`). Reads such as `kubectl get`, `terraform plan` and any `--dry-run` stay eligible for triage.

## Tests
New cases in `tests/worker/write-triage-rules.test.ts` fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
