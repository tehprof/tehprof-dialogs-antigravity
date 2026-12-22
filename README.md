# TehProf Dialogs for Antigravity: WhatsApp, Telegram and MAX with Bitrix24, amoCRM/Kommo and 1C

Plugin that connects Antigravity to [TehProf Dialogs](https://dialogs.tehprof.kz/?lang=en&utm_source=github&utm_medium=mcp&utm_content=antigravity), the service
that joins a company's WhatsApp, Telegram and MAX chats and calls with its CRM. Ask who is waiting for an answer, whom to
call back, get draft replies, move deals. Every message to a customer and every CRM change waits for your explicit yes.

- **Server address:** `https://dialogs.tehprof.kz/mcp` (Streamable HTTP, OAuth 2.1 sign-in in the browser, no API key)
- **Account:** a TehProf Dialogs account is required —
  [create one](https://dialogs.tehprof.kz/?auth=register&utm_source=github&utm_medium=mcp&utm_content=antigravity), 3-day trial, no automatic charges

## Antigravity

Install this plugin and sign in when Antigravity opens the browser.

## Gemini CLI

```
gemini extensions install https://github.com/tehprof/tehprof-dialogs
```

Then type `/mcp auth tehprof-dialogs` and sign in. Without the extension the same server is one command:
`gemini mcp add --transport http tehprof-dialogs https://dialogs.tehprof.kz/mcp`.

## Other assistants, features and prices

ChatGPT, Claude, VS Code, Cursor and Codex: see [tehprof-dialogs](https://github.com/tehprof/tehprof-dialogs).
Prices: [pricing.md](https://dialogs.tehprof.kz/pricing.md).

Help: [guide for every assistant](https://dialogs.tehprof.kz/help/ai-assistants/?lang=en&utm_source=github&utm_medium=mcp&utm_content=antigravity) ·
Support: support@tehprof.kz
