# Webhook Studio

A Liquid Glass Discord webhook composer for moderation logs, deployment alerts, error reports, panels, and operational messaging.

## Features

- Live Discord-style embed preview
- Username, avatar, content, embed, image, thumbnail, footer, author, timestamp, and field controls
- Payload JSON copy and download
- Optional browser-side test send to a webhook you control
- Moderation, deployment, and error-report presets

Everything is static and client-side. Webhook URLs are not sent anywhere except directly to Discord when you explicitly click **Send test**.

## Demo

GitHub Pages: https://fugitivebreach.github.io/webhook-studio/

## Local use

Open `index.html` directly or serve the folder:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080.

## License

MIT
