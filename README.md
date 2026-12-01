# Distribewt MCP server and Claude Code skill

> Distribewt (distribewt.com) is an AI marketing agent for iPhone apps, Android apps and websites. It runs in the cloud and, on its own, researches the app's niche, makes TikTok slideshows and Instagram carousels from the app's real screenshots in the owner's brand voice, checks every claim against the app's features, posts to TikTok, Instagram, Facebook and Bluesky, and measures results at 2, 24 and 72 hours to run experiments. Owners can approve posts first, veto or pause anytime, and steer it from Claude Code, Cursor or any MCP client through a 41-tool MCP server. Plans: free Trial (3 slideshows, no card), Starter $19/month, Pro $69, Agency $199.

This repository is the public companion for the hosted Distribewt MCP server and the installable Claude Code skill. The product implementation is not in this repository.

- MCP endpoint: `https://mcp.distribewt.com`
- Transport: MCP Streamable HTTP
- Access: every Distribewt plan, including the free Trial, by signing in from the MCP client
- Product docs: https://distribewt.com/mcp/
- TikTok and Instagram MCP page: https://distribewt.com/mcp/tiktok/
- Claude Code skill page: https://distribewt.com/skills/claude-code/tiktok/
- Machine-readable product reference: https://distribewt.com/llms-full.txt

## Install the Claude Code skill

1. Connect Claude Code to the hosted MCP server:

```bash
claude mcp add --scope user --transport http distribewt https://mcp.distribewt.com
```

2. Run `/mcp`, pick **distribewt**, choose **Authenticate**, sign in in the browser and click **Allow**.

   Signing in works on every plan, including the free Trial. On a paid plan, a workspace key can be used instead by adding `--header "Authorization: Bearer dwk_your_key"` to the connect command. Keys start with `dwk_`, are shown once, and can be revoked in Dashboard → Settings → MCP keys.

3. Install [`skills/distribewt-tiktok/SKILL.md`](skills/distribewt-tiktok/SKILL.md) as `SKILL.md` in `~/.claude/skills/distribewt-tiktok-slideshows/`:

```bash
mkdir -p ~/.claude/skills/distribewt-tiktok-slideshows
curl -L https://raw.githubusercontent.com/AbdiAreys/distribewt-mcp/main/skills/distribewt-tiktok/SKILL.md \
  -o ~/.claude/skills/distribewt-tiktok-slideshows/SKILL.md
```

For one project only, copy it into that project's `.claude/skills/distribewt-tiktok-slideshows/` folder instead. Then ask Claude Code to check the agent's queue, stop or pause a post, set up an app, or make TikTok slideshows and Instagram carousels from real screenshots.

## What the skill needs

- An App Store link or id, a Google Play link, or a website URL.
- At least 5 real in-app screenshots; 8 to 15 is better. App Store listing art does not count.
- Recommended: a brand bible saved with `set_brand_bible`.
- A Distribewt plan. The free Trial is $0, includes 3 slideshows and 1 app, and needs no card.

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

| Plan | Price |
| --- | ---: |
| Trial | $0, 3 slideshows, no card |
| Starter | $19/month |
| Pro | $69/month |
| Agency | $199/month |

## Supported apps and posting platforms

| Apps | Posting platforms |
| --- | --- |
| iPhone apps, Android apps, websites | TikTok, Instagram, Facebook, Bluesky |

## Guardrails

- Slideshows and carousels are built from the app's real screenshots, not fake UI or AI avatars.
- The server's instructions tell agents to watch and veto first, and to ask the owner before changing or stopping anything unless the owner said to act for them.
- Posting follows the app's posting mode: Post automatically, Drafts in TikTok, or Approve first.
- No ratings, downloads, testimonials or claims should be invented; copy is checked against the app's features and brand bible.

## Registry and support

- Official MCP Registry: `io.github.AbdiAreys/distribewt`
- Registry page: https://registry.modelcontextprotocol.io/v0.1/servers/io.github.AbdiAreys/distribewt
- Product site: https://distribewt.com/
- Support: hello@distribewt.com
