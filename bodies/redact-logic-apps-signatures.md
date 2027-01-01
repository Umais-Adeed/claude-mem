## Symptom
Anyone holding a Power Automate or Logic Apps trigger URL can run the flow. That is also what a Microsoft Teams "workflow" webhook is, the replacement for the old incoming webhooks. The URL is stored with its `sig=` value readable.

## Cause
`azure_sas_signature` names Logic Apps in its comment, but it requires base64 padding (`=` or `%3D`) after the 43 characters. Storage and Service Bus signatures have it. Trigger URLs use unpadded base64url (`…&sv=1.0&sig=KODuebWb…`), so they never match.

## Fix
Accept the unpadded form right after `sv=1.0&`, which is how these URLs are built. A bare 43-character `sig=` elsewhere stays readable, as an existing test requires. Changed in the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-logic-apps-signature.test.ts` covers a `logic.azure.com` and a `powerplatform.com` URL and two that are kept, and the Cowork parity sample is extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
