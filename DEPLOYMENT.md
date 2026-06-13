# 🚀 Railway Deployment Plan — saksham-mcp-server

A step-by-step guide to deploying the FastAPI-based Google MCP Server on [Railway](https://railway.app).

---

## 📋 Prerequisites

Before deploying, make sure you have completed these steps locally:

| # | Requirement | How to verify |
|---|-------------|---------------|
| 1 | **Google Cloud OAuth credentials** | `credentials.json` exists in project root |
| 2 | **OAuth token generated** | Run `python3 auth.py` locally → authorize in browser → `token.json` created |
| 3 | **Railway account** | Sign up at [railway.app](https://railway.app) |
| 4 | **GitHub repo** | Code pushed to a GitHub repository |
| 5 | *(Optional)* **Railway CLI** | `npm i -g @railway/cli` for CLI-based deployment |

> ⚠️ **Important**: `credentials.json` and `token.json` are git-ignored (as they should be). They will be passed to Railway as **environment variables**, never committed to the repo.

---

## 🏗️ Project Architecture

```
saksham-mcp-server/
├── server.py             # FastAPI app — main entry point
├── auth.py               # Google OAuth2 credential management
├── docs_tool.py          # Google Docs append tool
├── gmail_tool.py         # Gmail draft creation tool
├── railway.toml          # Railway build & deploy config
├── .python-version       # Pins Python to 3.11.9
├── requirements.txt      # Python dependencies
├── credentials.json      # (git-ignored) Google OAuth client secrets
├── token.json            # (git-ignored) Generated OAuth token
└── .gitignore            # Excludes secrets from git
```

---

## 🔧 Configuration Files

### `railway.toml` (already configured)
```toml
[build]
builder = "NIXPACKS"

[deploy]
startCommand = "uvicorn server:app --host 0.0.0.0 --port $PORT"
healthcheckPath = "/"
healthcheckTimeout = 100
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 5
```

### `.python-version`
```
3.11.9
```

---

## 🔑 Environment Variables

Set these in Railway **before** triggering the first deploy:

| Variable | Value | Required | Notes |
|---|---|---|---|
| `AUTO_APPROVE` | `true` | ✅ Yes | Skips the interactive y/n approval prompt (designed for local use only) |
| `GOOGLE_CREDENTIALS_JSON` | *Full contents of `credentials.json`* | ✅ Yes | Re-created as a file on cold start by `server.py` |
| `GOOGLE_TOKEN_JSON` | *Full contents of `token.json`* | ✅ Yes | Loaded by `auth.py` to authenticate with Google APIs |
| `PYTHON_VERSION` | `3.11.9` | ❌ Optional | Only needed if `.python-version` file is missing |

> `PORT` and `RAILWAY_ENVIRONMENT` are injected automatically by Railway — do **not** set them manually.

---

## 📝 Deploy Steps

### Option A — Dashboard (Recommended for first-time)

1. Go to [railway.app/new](https://railway.app/new)
2. Click **"Deploy from GitHub Repo"** → select `saksham-mcp-server`
3. **Before the first deploy completes**, go to the **Variables** tab and add:
   - `AUTO_APPROVE` = `true`
   - `GOOGLE_CREDENTIALS_JSON` = *(paste full contents of `credentials.json`)*
   - `GOOGLE_TOKEN_JSON` = *(paste full contents of `token.json`)*
4. Go to **Settings → Networking** → click **"Generate Domain"** to get a public URL
5. Railway will auto-build using Nixpacks and deploy

### Option B — CLI

```bash
# 1. Login to Railway
railway login

# 2. Initialize or link project
railway init                    # new project
# OR
railway link                    # existing project

# 3. Set environment variables
railway variables set AUTO_APPROVE=true
railway variables set GOOGLE_CREDENTIALS_JSON="$(cat credentials.json)"
railway variables set GOOGLE_TOKEN_JSON="$(cat token.json)"

# 4. Deploy
railway up

# 5. Generate a public domain (if not done via dashboard)
railway domain
```

---

## ✅ Post-Deploy Verification

Replace `<your-service>` with your actual Railway domain:

```bash
APP=https://<your-service>.up.railway.app

# 1. Health check
curl $APP/
# Expected: {"message":"Google MCP Server is running 🚀"}

# 2. List available tools
curl $APP/tools
# Expected: [{"name":"append_to_doc",...}, {"name":"create_email_draft",...}]

# 3. Test Google Docs append
curl -X POST $APP/append_to_doc \
  -H "Content-Type: application/json" \
  -d '{"doc_id":"<your-google-doc-id>","content":"Hello from Railway!"}'

# 4. Test Gmail draft creation
curl -X POST $APP/create_email_draft \
  -H "Content-Type: application/json" \
  -d '{"to":"test@example.com","subject":"Railway Test","body":"Deployed successfully!"}'
```

Tail live logs:
```bash
railway logs
```

---

## 🔄 How Auth Works in Deployment

```
┌─────────────────────────────────────────────────────┐
│                   Railway Server                     │
│                                                      │
│  1. server.py starts                                 │
│     └─ Writes GOOGLE_CREDENTIALS_JSON → credentials.json │
│                                                      │
│  2. API request comes in                             │
│     └─ Calls get_creds() in auth.py                  │
│        ├─ Loads GOOGLE_TOKEN_JSON env var             │
│        ├─ If token expired → refreshes via Google    │
│        └─ Returns valid credentials                  │
│                                                      │
│  3. Auto-approval (no manual prompt in cloud)        │
│     └─ RAILWAY_ENVIRONMENT detected → auto-approved  │
└─────────────────────────────────────────────────────┘
```

---

## 🔐 Token Refresh Considerations

Railway containers are **ephemeral** — filesystem resets on every redeploy. The `GOOGLE_TOKEN_JSON` env var is the single source of truth.

### Simple path (recommended for dev/hobby)
- Google's refresh token is long-lived
- `auth.py` auto-refreshes expired access tokens in memory
- If the refresh token itself expires (rare), re-run `python3 auth.py` locally and update `GOOGLE_TOKEN_JSON` in Railway

### Robust path (for production)
- Attach a **Railway Volume** (Settings → Volumes)
- Modify `auth.py` to persist refreshed tokens to the mounted volume
- This way refreshed tokens survive redeploys

---

## 🛠️ Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `Missing or invalid GOOGLE_TOKEN_JSON` | Env var not set or token fully expired | Set/update `GOOGLE_TOKEN_JSON` in Railway variables |
| `credentials.json not found` | `GOOGLE_CREDENTIALS_JSON` env var missing | Set it in Railway variables |
| Health check fails | App not binding to `$PORT` | Ensure `railway.toml` has `--port $PORT` |
| `403 access_denied` on OAuth | Email not added as test user | Add your email in Google Cloud Console → OAuth consent screen → Audience |
| App crashes on cold start | Python version mismatch | Ensure `.python-version` contains `3.11.9` |

---

## 🧹 Optional Cleanups

- `render.yaml` can be removed if you're exclusively using Railway
- Update `README.md` to reference Railway as the deployment target
- Consider adding rate limiting or API key auth for production use
