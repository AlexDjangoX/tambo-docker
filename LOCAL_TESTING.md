# Local Testing Guide - Tambo Docker Instance

Complete guide to test your app (running on port 3000) against local Tambo Docker instance.

## Prerequisites

- Docker Desktop running
- Tambo repository cloned at `C:\Users\alexm\js\verb\tambo`

## Step 1: Start Tambo Docker Stack

```bash
cd C:\Users\alexm\js\verb\tambo
./scripts/cloud/tambo-start.sh
```

**Wait for services to start** (check with `docker ps` - should see `tambo_api`, `tambo_web`, `tambo_postgres` running)

## Step 2: Set Up Authentication

Tambo requires OAuth credentials to sign in. Choose one:

### Option A: GitHub OAuth (Recommended for Local Testing)

1. Go to https://github.com/settings/developers
2. Click "New OAuth App"
3. Fill in:
   - **Application name:** `Tambo Local`
   - **Homepage URL:** `http://localhost:3210`
   - **Authorization callback URL:** `http://localhost:3210/api/auth/callback/github`
4. Click "Register application"
5. Copy the **Client ID** and generate a **Client secret**
6. Edit `docker.env`:
   ```bash
   GITHUB_CLIENT_ID=your-github-client-id-here
   GITHUB_CLIENT_SECRET=your-github-client-secret-here
   ```
7. Restart Docker:
   ```bash
   docker compose --env-file docker.env down
   docker compose --env-file docker.env up -d
   ```

### Option B: Google OAuth

1. Go to https://console.cloud.google.com/apis/credentials
2. Create a new OAuth 2.0 Client ID
3. Set authorized redirect URI: `http://localhost:3210/api/auth/callback/google`
4. Copy **Client ID** and **Client secret**
5. Edit `docker.env`:
   ```bash
   GOOGLE_CLIENT_ID=your-google-client-id-here
   GOOGLE_CLIENT_SECRET=your-google-client-secret-here
   ```
6. Restart Docker (same as above)

## Step 3: Get Your API Key

1. Open http://localhost:3210 in your browser
2. Create account/login
3. Create a project
4. Go to project settings
5. Copy the API key

## Step 4: Update Your App Code

**Hardcode these values in your app:**

```typescript
// Replace https://api.tambo.ai with:
const TAMBO_API_URL = 'http://localhost:3211/v1';
const TAMBO_API_KEY = 'paste-your-api-key-here';
```

**Example - Create a thread:**
```typescript
const response = await fetch('http://localhost:3211/v1/threads/advancestream', {
  method: 'POST',
  headers: {
    'x-api-key': 'paste-your-api-key-here',
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    messageToAppend: {
      role: 'user',
      content: [{ type: 'text', text: 'Hello!' }]
    }
  }),
});
```

## Step 5: Verify It Works

**Test health endpoint:**
```bash
curl http://localhost:3211/health
```

**Test with your API key:**
```bash
curl http://localhost:3211/v1/threads -H "x-api-key: your-api-key"
```

## Ports Reference

- **Tambo API:** `http://localhost:3211`
- **Tambo Dashboard:** `http://localhost:3210`
- **Your App:** `http://localhost:3000`

## Troubleshooting

**Services not starting?**
```bash
docker ps
# Check if tambo_api, tambo_web, tambo_postgres are running
```

**Can't connect?**
- Make sure Docker Desktop is running
- Check `docker ps` shows containers are up
- Try `curl http://localhost:3211/health`

**API key not working?**
- Make sure you copied the key from http://localhost:3210
- Verify you're using `x-api-key` header (not `Authorization`)

**OAuth error "invalid_client"?**
- Make sure you set `GITHUB_CLIENT_ID`/`GITHUB_CLIENT_SECRET` or `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` in `docker.env`
- Restart Docker containers after updating `docker.env`
- Verify callback URLs match exactly (including `http://` vs `https://`)
