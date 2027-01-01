## Symptom
Keys for OpenAI, Anthropic, Groq, Perplexity and others are redacted, but keys for Together AI, Jina AI, Cursor, Voyage AI and Weights & Biases are stored readable when a session prints a `.env` file, an MCP config or a `wandb login` command.

## Cause
No built-in pattern knows their prefixes: `tgp_v1_`, `jina_`, `key_` + 64 hex, `pa-` and `wandb_v1_`.

## Fix
Add a pattern for each with its fixed length, in the formats Gitleaks, TruffleHog and Nosey Parker use. Two could look like ordinary text, so they are stricter: `pa-` also needs a digit and a capital, and `key_` needs 64 hex characters. Old W&B keys are 40 bare hex characters, the same as a git commit, and are left alone. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-more-ai-keys.test.ts` covers each key and four lookalikes that are kept. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
