# WhatsApp Turbo GPT

A legacy Node.js prototype for connecting WhatsApp to an OpenAI model through the third-party Baileys client. The handler uses a configurable prompt and a rolling chat-history file. This is a fork of [Harshit Sharma’s project](https://github.com/harshitethic/whatsapp-turbo-gpt). Original credits and terms are in [LICENSE](LICENSE); see the upstream project for its original tutorial.

## Repository map

| Path | Purpose |
| --- | --- |
| `index.js` | Starts the WhatsApp session and dispatches messages |
| `harshitethic.js` | Builds an OpenAI request and handles the reply |
| `custom_prompt.txt` | Default prompt read by the handler |
| `chat_history.json` | File used for local message history; never commit real conversations |
| `package.json` | Node.js dependencies and the `start` script |

## Inspect locally

Use Node.js and npm in an isolated clone. No specific Node.js version is pinned. These commands check syntax without installing dependencies or connecting WhatsApp:

```sh
node --check index.js
node --check harshitethic.js
```

The historical run command is `npm start`. A live run would need a permitted test account and a private OpenAI API key. This repo uses a legacy OpenAI SDK, old model assumptions and third-party WhatsApp automation; current service compatibility is unverified. Do not use committed session or key material, expose the cached history, use bundled dependency archives as a substitute for review, or automate unsolicited messages.
