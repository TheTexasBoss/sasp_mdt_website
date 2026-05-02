# SASP MDT Website

A full PC-first web MDT for FiveM roleplay with dashboard, Gang Unit reports, warrants, BOLOs, unit status, incident reports, persons, vehicles, arrests with evidence photo uploads, and command controls.

## Features
- Desktop/PC-only styled MDT interface
- Local database in the browser using localStorage
- Report image generation in the browser using html2canvas
- Node/Express backend for Discord webhook posting
- Category webhook routing for BOLOs, Arrests, Gang Unit Reports, Warrants, Reports, Persons, Vehicles, Units, and Command Logs
- Arrest evidence picture upload support
- Report PNG attached to Discord webhook message
- Evidence photos attached to Discord webhook message

## Setup
1. Install Node.js.
2. Open this folder in a terminal.
3. Run:

```bash
npm install
```

4. Copy `.env.example` to `.env` and paste your Discord webhook URLs.

```bash
cp .env.example .env
```

5. Start the server:

```bash
npm start
```

6. Open:

```text
http://localhost:3000
```

## Discord Webhook Security
Recommended setup is to keep webhook URLs inside `.env`, not inside the browser. Leave `ALLOW_CLIENT_WEBHOOKS=false` unless you are only testing locally.

## Hosting
This can be hosted on a VPS, Render, Railway, or any Node.js hosting provider. Static-only hosts like Netlify can host the frontend, but webhook image/file upload requires the Node backend.
