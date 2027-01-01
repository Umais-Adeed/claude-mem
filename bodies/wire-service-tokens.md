## Symptom
With the wire gateway on, a Notion, Linear, Docker, Vault, Shopify or Databricks key, or one of dozens of others, goes out to the model and into the gateway's stored conversation when no word like `token=` stands beside it, as in `cli login <key>` or a bare line of output. The memory hook redacts the same keys.

## Cause
The gateway has its own short list of key formats (OpenAI, Anthropic, GitHub, Google, Slack, Stripe live keys, AWS, npm and a few more). The hook's list has grown since, and this one has not.

## Fix
Also use the hook's built-in patterns here, except the ones this list already handles and cookies. A format added for the hook now counts for both. Each pattern keeps its cheap check, so the 1 MiB speed tests still pass.

## Tests
`tests/wire-gateway/privacy-service-tokens.test.ts` covers eight services, a JWT that keeps its kind, and ordinary text. The eight fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
