## Symptom
Slack and Discord webhook URLs lose their secret before they are stored. Webhook URLs for Zapier, Feishu and Lark bots, Google Chat, DingTalk and WeCom are stored whole, and whoever reads one can post to that channel or start that Zap.

## Cause
Only `slack_webhook` and `discord_webhook` exist.

## Fix
Add one `chat_webhook` pattern for the five services, built like the two existing ones: the host has to start the URL, and only the secret part is replaced, so the host and ids stay readable. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-chat-webhooks.test.ts` covers each service and three URLs that are kept. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
