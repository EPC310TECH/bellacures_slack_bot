# Bellacures Slack Assistant

A small Slack bot that answers `@Bellacures Assistant` mentions in channels (replying in a thread) and direct messages, using the Claude API. It runs as one Vercel function.

Billing: the API key comes from the Claude Console org linked to the Bellacures Team plan, so usage draws from the plan's pooled monthly API credits first (1 Premium + 1 Standard seat = $120/month). Set a Console spend limit so it can't bill past that.

## 1. Claim the API credits (Team plan Owner)
1. claude.ai → Organization settings → Billing → **API credits** → **Link organization**. You can link only one Console org, so pick the one you'll keep.
2. In the Console (platform.claude.com): Settings → Limits → set a monthly spend limit (e.g. $120).
3. Create an API key → this is `ANTHROPIC_API_KEY`.

## 2. Deploy to Vercel
1. Push this folder to a GitHub repo and import it in Vercel (or run `vercel` from this folder).
2. Add these environment variables in Vercel → Project → Settings → Environment Variables:

| Variable | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | yes | From step 1 |
| `SLACK_BOT_TOKEN` | yes | `xoxb-…` from step 3 |
| `SLACK_SIGNING_SECRET` | yes | From step 3 |
| `CLAUDE_MODEL` | no | Default `claude-sonnet-5-5`; `claude-haiku-5-5` is cheaper |
| `MAX_TOKENS` | no | Default 1500 (caps reply length/cost) |
| `HISTORY_LIMIT` | no | Thread messages sent as context, default 20 |
| `ALLOWED_CHANNELS` | no | Comma-separated channel IDs; empty = any channel the bot is in |
| `SYSTEM_PROMPT` | no | Override the bot's instructions |

3. Redeploy after adding variables. Visiting `https://YOUR-PROJECT.vercel.app/api/slack/events` should say the bot is running.

## 3. Create the Slack app
1. api.slack.com/apps → **Create New App** → **From a manifest** → pick the workspace → paste `slack-manifest.yml` (put your Vercel URL in `request_url`).
2. **Install to Workspace** → copy the Bot User OAuth Token (`xoxb-…`) → `SLACK_BOT_TOKEN`.
3. Basic Information → **Signing Secret** → `SLACK_SIGNING_SECRET`.
4. Redeploy on Vercel, then in Event Subscriptions confirm the Request URL shows **Verified**.
5. Invite the bot to a channel: `/invite @Bellacures Assistant`.

## Using it
- In a channel: `@Bellacures Assistant how do I…` → it replies in the thread. Mention it again in the thread to follow up; it reads the whole thread.
- In a DM: just message it.

## Cost control
- The Console spend limit is the hard stop.
- `CLAUDE_MODEL=claude-haiku-5-5` and a lower `MAX_TOKENS` stretch the credits further.
- `ALLOWED_CHANNELS` keeps it out of busy channels.
