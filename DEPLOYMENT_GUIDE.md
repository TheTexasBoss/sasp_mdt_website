# SASP MDT Website - Live Deployment Guide

This package is a real Node/Express website. It includes:
- Frontend MDT website in `public/`
- Backend API in `server/server.js`
- Discord webhook posting with generated report document image
- Evidence photo upload support on Arrest Reports

## Local Test

```bash
npm install
npm start
```

Open:

```txt
http://localhost:3000
```

## Discord Webhooks

Preferred secure method: add webhook URLs as environment variables on your host.

```env
WEBHOOK_BOLOS=https://discord.com/api/webhooks/...
WEBHOOK_ARRESTS=https://discord.com/api/webhooks/...
WEBHOOK_GANG=https://discord.com/api/webhooks/...
WEBHOOK_WARRANTS=https://discord.com/api/webhooks/...
WEBHOOK_REPORTS=https://discord.com/api/webhooks/...
WEBHOOK_PERSONS=https://discord.com/api/webhooks/...
WEBHOOK_VEHICLES=https://discord.com/api/webhooks/...
WEBHOOK_UNITS=https://discord.com/api/webhooks/...
WEBHOOK_COMMAND=https://discord.com/api/webhooks/...
ALLOW_CLIENT_WEBHOOKS=false
```

If you set `ALLOW_CLIENT_WEBHOOKS=true`, the website's Command Controls page can use webhook URLs saved in the browser. This is easier, but less secure.

## Deploy on Render

1. Create a free Render account.
2. Click **New +** then **Web Service**.
3. Connect your GitHub repository or upload this project to GitHub first.
4. Use these settings:
   - Runtime: Node
   - Build Command: `npm install`
   - Start Command: `npm start`
5. Add environment variables from the Discord Webhooks section.
6. Deploy.

Render will give you a public website URL.

## Deploy on Railway

1. Create a Railway account.
2. Create a new project.
3. Upload/connect this project.
4. Add environment variables.
5. Railway should detect Node automatically.
6. Start command: `npm start`.

## Important Security Notes

- Do not post your Discord webhook URLs publicly.
- Use environment variables on the hosting provider.
- This starter stores submitted records in browser local storage and sends documents to Discord. For a true shared database, add MongoDB, MySQL, or Supabase.
- Evidence photos are forwarded to Discord and deleted from the temporary server upload folder after posting.

## File Structure

```txt
sasp_mdt_website/
├─ public/
│  ├─ index.html
│  ├─ styles.css
│  └─ app.js
├─ server/
│  └─ server.js
├─ uploads/
├─ package.json
├─ .env.example
├─ render.yaml
├─ Procfile
└─ DEPLOYMENT_GUIDE.md
```
