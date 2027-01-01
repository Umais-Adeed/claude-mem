## Symptom
With the wire gateway on, `head -5 key.pem`, or output that a tool cut short, keeps its private key lines: they go out to the model and into the gateway's own copy of the conversation. The memory hook redacts the same text.

## Cause
`privateKeySpans` needs an END line after the BEGIN line and stops when there is none.

## Fix
When no END line is left, look for cut keys with the hook's own `private_key_pem` pattern, which already knows their shape. A sentence that only mentions the BEGIN line is kept.

## Tests
`tests/wire-gateway/privacy-cut-private-key.test.ts` covers a plain cut key, one in a JSON string, and one after a whole key. It fails on main and passes here. The 1 MiB speed tests still pass.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
