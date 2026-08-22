# Deploy MCP server on Render (Railway replacement)

Use this when Railway free trial ends. The app already auto-approves requests when `RENDER` is set (see `server.py`).

## 1. Create the service

1. [Render](https://render.com) → **New** → **Blueprint**
2. Connect repo **`Rukhsar24081998/MCP-SERVER`** (uses `render.yaml`)
3. Or **New Web Service** → Python → same repo, start command:
   `uvicorn server:app --host 0.0.0.0 --port $PORT`

## 2. Environment variables

Copy these from your old Railway project if you still have access. Otherwise regenerate locally with `python3 auth.py`.

| Variable | Required |
|----------|----------|
| `AUTO_APPROVE` | `true` |
| `GOOGLE_CREDENTIALS_JSON` | Full contents of `credentials.json` |
| `GOOGLE_TOKEN_JSON` | Full contents of `token.json` |

## 3. Verify

```bash
curl https://YOUR-SERVICE.onrender.com/
curl https://YOUR-SERVICE.onrender.com/tools
```

First request on free tier may take ~1 minute (cold start).

## 4. Update Weekly Pulse repo

In **Weekly_Pulse_Grow-** GitHub → **Settings → Secrets**:

| Secret | New value |
|--------|-----------|
| `MCP_SERVER_URL` | `https://YOUR-SERVICE.onrender.com` (no trailing slash) |

Local `.env`:

```bash
MCP_SERVER_URL=https://YOUR-SERVICE.onrender.com
```

Then run **Actions → Weekly Pulse** with **`publish: true`**.
