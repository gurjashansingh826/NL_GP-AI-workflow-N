# NL_GP-AI-workflow-N

## Original description

Introduction - It's AI-powered product discovery workflow built using n8n that analyses publicly available customer reviews and feedback to identify recurring pain points, customer expectations, repeat-booking drivers, and unmet needs.
Function - The workflow helps to generate data-driven product insights, with a special focus on improving customer retention and the 90-day repeat booking rate for Urban Company.
How it works - First, after receiving the chat message - - - -the query is analysed & extract the information from the file in the google drive tool - - - - - then, AI Agent ( as per the instruction given in the prompt ) analyze all the required data - - - - - and use the Open AI Chat Model to present the data - - - - - AI agent also use Simple memory to remember the recent queries asked to maintain the flow - - - - - & AI agent is also connected with the tool i.e. GitHub MCP Client ( workflow calls the GitHub MCP Client if asked specifically ).

---

## What is actually in this repository

This repo contains an **n8n workflow export**, not a web application:

- `NL_GP-AI-workflow-N.json` - the workflow (6 nodes)
- `render.yaml` - Render Blueprint that deploys an **n8n instance** which runs the workflow

The workflow:

```
Chat Trigger -> AI Agent -> OpenAI Chat Model
                            -> Simple Memory
                            -> Google Drive (download CSV)
                            -> GitHub MCP Client
```

## Why the previous Render deploy failed

A normal *New > Web Service* deploy expects to build and run an app
(`package.json`, a `Dockerfile`, a start command, ...). This repo has none of
those - only a JSON workflow - so the build had nothing to start and failed.

n8n is the engine that executes the JSON. So we deploy **n8n itself** on
Render, then import the JSON into it.

## Deploy on Render

### Option A - one click

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/gurjashansingh826/NL_GP-AI-workflow-N)

This creates two resources from `render.yaml`:

| Resource | Type | Plan |
|---|---|---|
| `nl-gp-ai-workflow` | Web service (n8n image) | free |
| `n8n-db` | Render Postgres | free |

### Option B - manual

1. Render Dashboard -> **New > Blueprint**
2. Connect GitHub, pick this repo, branch `main`
3. Click **Deploy Blueprint**
4. Wait for both resources to turn green
5. Open the web service URL (shown at the top of the service page)

> Render needs access to your GitHub repo. If it is not listed, connect GitHub
> under *Account Settings > GitHub* and grant access to this repository.

## After the first deploy (required)

The n8n engine will be running, but the workflow is not imported automatically.

1. Open your service URL and create the **owner account** (first-run screen).
2. Go to **Workflows > Import from URL** and paste:
   `https://raw.githubusercontent.com/gurjashansingh826/NL_GP-AI-workflow-N/main/NL_GP-AI-workflow-N.json`
3. Open **NL_GP-AI-workflow-N** and add the missing credentials:
   - **OpenAI Chat Model** -> OpenAI API key credential.
   - **Download file in Google Drive** -> Google Drive OAuth2 credential.
     The node points at `urban_company_discovery_engine_salon_updated_v2 (1).csv`;
     that file must be visible to the Google account you authorize.
   - **GitHub MCP Client** -> HTTP Bearer Auth credential holding a GitHub
     token for `https://api.githubcopilot.com/mcp/`.
4. **Fix the model name.** The JSON requests `gpt-6.1-terra`, which is not a
   valid OpenAI model. Change it to a real one (for example `gpt-4o-mini`),
   otherwise the AI Agent errors.
5. **Set the webhook URL** so the chat trigger is reachable publicly:
   - Service -> **Environment** -> add `WEBHOOK_URL`
     with value `https://<your-service>.onrender.com/`
   - Save and redeploy.
6. Activate the workflow and test the chat.

## Free plan limits (important)

| Limit | Effect |
|---|---|
| Web service sleeps after 15 min idle | ~1 minute cold start on next visit |
| 0.1 CPU / 512 MB RAM | Slow; heavy runs can run out of memory |
| Free Postgres expires after 30 days | Saved workflows and credentials become unavailable unless upgraded |

To make it permanent, change the plans in `render.yaml`:

```yaml
services:
  - type: web
    plan: 1c-2g        # 1 CPU / 2 GB
databases:
  - name: n8n-db
    plan: 0.1c-256mb   # paid, non-expiring
```

Then commit and push, and Render re-syncs the Blueprint.

## Troubleshooting

- **Deploy fails immediately** - make sure you used `New > Blueprint`,
  not `New > Web Service`.
- **Service is up but the workflow is missing** - do the import step above.
- **"Credentials could not be decrypted"** - `N8N_ENCRYPTION_KEY` changed.
  It must stay identical for the life of the instance.
- **Chat opens but never answers** - `WEBHOOK_URL` is not set, or the OpenAI
  model name is invalid.
- **Google Drive 404** - the authorized Google account cannot see that file ID.
