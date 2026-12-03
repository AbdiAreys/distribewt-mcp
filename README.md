# Distribewt MCP server and Claude Code skill

> The $9/month autonomous app-marketing agent for iPhone apps, Android apps, and websites, after a $0 no-card Trial. It researches your niche, builds slideshows from real screenshots in your brand voice, posts to TikTok, Instagram, Facebook, and Bluesky, measures performance, and runs A/B experiments in the cloud. Steer it from Claude Code, Claude Desktop, Cursor, or any Streamable HTTP MCP client.

This repository is the public companion for the hosted Distribewt MCP server and the installable Claude Code skill. The product implementation is not in this repository.

- Website: https://distribewt.com
- MCP endpoint: `https://mcp.distribewt.com`
- Transport: MCP Streamable HTTP, stateless
- Access: OAuth browser sign-in on every plan, including the free Trial; revocable `dwk_` bearer keys on paid plans starting at $9/month
- MCP guide: https://distribewt.com/mcp/
- TikTok and Instagram MCP workflow: https://distribewt.com/mcp/tiktok/
- Claude Code skill page: https://distribewt.com/skills/claude-code/tiktok/
- Machine-readable product reference: https://distribewt.com/llms-full.txt

## Connect the MCP server

Claude Code:

```bash
claude mcp add --scope user --transport http distribewt https://mcp.distribewt.com
```

Then run `/mcp`, pick **distribewt**, choose **Authenticate**, sign in in the browser and click **Allow**.

Signing in works on every plan, including the free Trial. On a paid plan, a workspace key can be used instead by adding `--header "Authorization: Bearer dwk_your_key"` to the connect command. Keys start with `dwk_`, are shown once, and can be revoked in Dashboard → Settings → MCP keys.

Claude Desktop, Cursor and other Streamable HTTP MCP clients use the same endpoint: `https://mcp.distribewt.com`. Client-specific setup is in the [MCP guide](https://distribewt.com/mcp/).

## Install the Claude Code skill

Install [`skills/distribewt-marketing-agent/SKILL.md`](skills/distribewt-marketing-agent/SKILL.md) as `SKILL.md` in `~/.claude/skills/distribewt-marketing-agent/`:

```bash
mkdir -p ~/.claude/skills/distribewt-marketing-agent
curl -L https://raw.githubusercontent.com/AbdiAreys/distribewt-mcp/main/skills/distribewt-marketing-agent/SKILL.md \
  -o ~/.claude/skills/distribewt-marketing-agent/SKILL.md
```

For one project only, copy it into that project's `.claude/skills/distribewt-marketing-agent/` folder instead. Then ask Claude Code to check the agent's queue, stop or pause a post, set up an app, or make slideshows and carousels from real screenshots.

## What the skill needs

- An App Store link or id, a Google Play link, or a website URL.
- At least 5 real in-app screenshots; 8 to 15 is better. App Store listing art does not count.
- Recommended: a brand bible saved with `set_brand_bible`.
- A Distribewt plan. The free Trial is $0, includes 3 free sample slideshows and 1 app, and needs no card. Paid plans start at $9/month.

## What the MCP server does

The hosted agent does the marketing in Distribewt's cloud. Claude Code, Claude Desktop, Cursor or another MCP client uses the 41-tool server to set it up, watch it, veto it and steer it:

| Group | Tools |
| --- | --- |
| Orientation | `how_it_works`, `get_setup_guide`, `agent_status`, `agent_activity` |
| Setup | `add_app`, `get_app`, `list_apps`, `delete_app`, `create_upload_link`, `get_app_setup`, `set_brand_bible`, `add_feature`, `connect_account`, `wait_for_account`, `list_social_accounts`, `set_posting_mode`, `get_posting_mode`, `set_wake_times`, `set_agent_enabled`, `connect_revenuecat` |
| Watch | `list_queue`, `list_schedules`, `list_posts`, `get_post`, `list_proposals`, `weekly_report`, `usage`, `list_templates` |
| Veto and control | `stop_scheduled_post`, `reject_proposal`, `approve_proposal`, `pause_agent`, `resume_agent`, `reject_post` |
| Make by hand | `generate_slideshows`, `wait_for_job`, `job_status`, `regenerate_post`, `update_caption`, `approve_post`, `schedule_post` |

It also provides a `weekly_batch` prompt and a `distribewt://posts/{postId}/slides/{n}` resource that returns a rendered slide as a PNG.

## Plans

Every plan runs the same full cloud agent: weekly niche research, A/B experiments, 2h/24h/72h performance measurement, RevenueCat install estimates, and MCP access. Plans scale volume, apps, accounts, wake-ups, and viral format recreations.

| Plan | Monthly | Yearly (2 months free) | Approved slideshows / month | Apps | Wake-ups | Accounts / app | Viral format recreations |
| --- | ---: | ---: | ---: | --- | --- | --- | ---: |
| Trial | $0, no card | — | 3 free samples | 1 | Once a day | Up to 2 | 0 |
| Starter | $9 | $90/year (~$8/month) | 30 | 1 | Once a day | Up to 2 | 0 |
| Pro | $39 | $390/year (~$33/month) | 100 | 3 | Twice a day per app | Up to 3 | 2/month |
| Agency | $149 | $1,490/year (~$125/month) | 300 | 15 (agent active on 5) | Twice a day per active app | Up to 6 | 6/month |

A slideshow counts only when approved, not when drafted; the first 3 redos of each slideshow are free. Top-ups are 25 extra approved slideshows for $10 and never expire. Promotion codes are disabled on the $9 Starter plan and apply only to Pro and Agency. There is no first-month 50% offer.

Autonomy modes are approve-each, approve-plan, auto-veto, or full autonomous autopilot. Paid plans include all four; Trial includes approve-each and autonomous.

## Supported apps and posting platforms

| Apps | Posting platforms |
| --- | --- |
| iPhone apps, Android apps, websites | TikTok, Instagram, Facebook, Bluesky |

## Guardrails

- Slideshows and carousels are built from the app's real screenshots, not fake UI or AI avatars.
- The server's instructions tell agents to watch and veto first, and to ask the owner before changing or stopping anything unless the owner said to act for them.
- Posting follows the app's posting mode: Post automatically, Drafts in TikTok, or Approve first.
- No ratings, downloads, testimonials or claims should be invented; copy is checked against the app's features and brand bible.

## Official MCP Registry manifest

[`server.json`](server.json) is the Official MCP Registry manifest for the hosted remote server. It uses the registry server name `io.github.AbdiAreys/distribewt` and points clients to `https://mcp.distribewt.com` over Streamable HTTP.

- Product site: https://distribewt.com/
- Support: hello@distribewt.com
