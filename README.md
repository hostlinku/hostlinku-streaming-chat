# Hostlinku Streaming Chat

A minimal Node.js example that streams responses from Hostlinku models in the **Priority**, **Performance**, or **Serverless** service modes to a browser with server-sent events (SSE). Uses built-in Node.js modules and a plain HTML page.

## Run it locally

Clone this repository and use Node.js 22 or newer. Create an API key in the [Hostlinku Console](https://console.hostlinku.cloud/) and pick an active streaming model (for example `deepseek-v4-1-flash` or `glm-5-3-flash`) from [Models & Pricing](https://hostlinku.com/pricing) or the [Models Guide](https://docs.hostlinku.com/models).

```sh
# Bash
read -rsp 'Hostlinku API key: ' HOSTLINKU_API_KEY
export HOSTLINKU_API_KEY
export HOSTLINKU_MODEL=deepseek-v4-1-flash
node server.mjs
```

In zsh use `read -rs 'HOSTLINKU_API_KEY?Hostlinku API key: '` in place of the Bash prompt above. On PowerShell 7:

```powershell
$env:HOSTLINKU_API_KEY = Read-Host -MaskInput "Hostlinku API key"
$env:HOSTLINKU_MODEL = "deepseek-v4-1-flash"
node server.mjs
```

Open the printed URL, normally `http://127.0.0.1:8787`. Set `PORT` in the environment if that port is in use. Sending a prompt makes one billable request with a 256-token output limit.

The page calls the local server, which keeps the API key in its environment and forwards the SSE stream from Hostlinku. This example binds to loopback and is intended for local development. If adapting it for public hosting, add app authentication and request limits appropriate for your users.

## Bahasa Indonesia

Contoh chat streaming dengan Node.js tanpa dependensi tambahan. Atur API key dan ID model (mis. `deepseek-v4-1-flash`), jalankan `node server.mjs`, lalu buka URL yang muncul. API key tetap aman di proses server.

[Streaming API reference](https://docs.hostlinku.com/chat-completions) · [Models & Pricing](https://hostlinku.com/pricing) · [Hostlinku](https://hostlinku.com/)