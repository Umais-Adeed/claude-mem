## Symptom
An OpenShift access token (`sha256~…`) is stored readable. People paste `oc login --token=sha256~… --server=…` straight from the web console, and `oc whoami -t` and the kubeconfig print the same token.

## Cause
Older clusters used opaque tokens, and newer ones use this prefix, which no built-in pattern knows.

## Fix
Add a built-in pattern with the format Gitleaks uses, to the worker, the Cowork hook, the eve provider and the docs table. Image digests (`sha256:…`) are not affected.

## Tests
`tests/utils/redaction-openshift-token.test.ts` and the two parity lists. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
