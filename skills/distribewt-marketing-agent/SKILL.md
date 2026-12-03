---
name: distribewt-marketing-agent
description: "Steer Distribewt's hosted marketing agent through its MCP server: check what it will post, veto or stop a post, pause it, change settings, or make app slideshows and carousels by hand. Use when the user asks Claude Code about their Distribewt agent, its posts or its queue, or to make, approve or schedule posts for TikTok, Instagram, Facebook or Bluesky."
---

# Distribewt marketing agent

Distribewt runs a full marketing agent in its own cloud for iPhone apps, Android apps and websites, with paid plans starting at $9/month after a $0 no-card Trial. It researches, writes, builds slides from the app's real screenshots, posts to TikTok, Instagram, Facebook and Bluesky, measures results, and runs A/B experiments without your help. You are here to steer it, not to do its work. Watch and veto first. Making a slideshow by hand is the secondary path. This skill is the workflow, not a second product.

## Before you start

- Any Distribewt plan, including the free Trial: connect by signing in from Claude Code. Trial limits still apply (3 free approved sample slideshows, 1 app); paid plans start at $9/month.
- Optional, paid plans only: a dwk_ key from the dashboard (Settings, then MCP keys) instead of signing in. It is shown once; keep it secret.
- The app's App Store link or id, its Google Play link, or the website URL, plus at least 5 real in-app screenshots (8 to 15 is better). App Store listing art does not count.
- Recommended: a brand bible (markdown, 400 to 30,000 characters) saved with set_brand_bible.

## Connect

```bash
claude mcp add --scope user --transport http distribewt https://mcp.distribewt.com
```

Then run /mcp, pick distribewt, choose Authenticate, sign in in the browser and click Allow. On a paid plan you can instead add --header "Authorization: Bearer dwk_your_key" to the command.

Claude Desktop, Cursor and other MCP clients use the same Streamable HTTP URL: sign in if the client supports it, or on a paid plan send an Authorization: Bearer dwk_... header. Client setup for every app: https://distribewt.com/mcp/ . Companion repo: https://github.com/AbdiAreys/distribewt-mcp

## Tools you will use

- Setup: get_setup_guide, list_apps, add_app, create_upload_link, get_app_setup, set_brand_bible, add_feature, delete_app
- Accounts: connect_account, wait_for_account, list_social_accounts
- Generation: list_templates, generate_slideshows, wait_for_job, job_status, usage
- Review: list_posts, get_post, update_caption, approve_post, reject_post, regenerate_post
- Posting: get_posting_mode, schedule_post, list_schedules, list_queue, stop_scheduled_post
- Agent: how_it_works, agent_status, list_queue, agent_activity, stop_scheduled_post, pause_agent, resume_agent, set_agent_enabled, set_wake_times, list_proposals, approve_proposal, reject_proposal, weekly_report

## Workflow

0. Steer first: how_it_works, then agent_status, list_queue and agent_activity for the app. If something looks wrong, stop_scheduled_post or pause_agent, after asking the person.
1. Check state: list_apps, then get_setup_guide for the app.
2. Add the app: add_app with the App Store link, Google Play link, website URL, id, or "search: <name>".
3. Get screenshots in: create_upload_link gives the person a page to upload, or an upload URL for files you can read.
4. Connect accounts: connect_account { platform } gives the person a sign-in link for TikTok, TikTok Business, Instagram or Facebook, then wait_for_account confirms the account arrived. Bluesky is not offered by connect_account because it needs an app password; the person connects it on the dashboard's Accounts page (https://app.distribewt.com/accounts), and list_social_accounts confirms it. TikTok's direct sign-in only finishes in the browser that started it, so if the link does not connect, have the person add TikTok on the Accounts page; wait_for_account picks it up either way.
5. Make one by hand (optional): list_templates, then generate_slideshows with count 1-5 and the aspect that fits the placement (9:16 vertical or 3:4 portrait); watch with wait_for_job.
6. Review every slideshow: list_posts then get_post for hooks, captions, slide previews and the QC verdict. Fix with update_caption, regenerate_post (3 free per slideshow) or reject_post with a reason.
7. Check placement before approving: slides are checked for platform-button overlap automatically. get_post lists watermarked 720px preview images (valid for an hour); save them to run the free checkers below on the pictures. Clean exports stay locked until the slideshow is approved.
8. Approve: approve_post once the person says yes. Approval is final, counts against the monthly allowance, and gives the slideshow the next free slot on the app's accounts by itself.
9. Schedule: check list_queue first — approval already gives the slideshow the next free slot on the app's accounts, and list_queue shows the schedule ids stop_scheduled_post needs. To move it to the time the person asked for, stop_scheduled_post each auto slot, then schedule_post with account ids and an ISO-8601 time in the workspace timezone. schedule_post on an already-scheduled slideshow adds another post instead of replacing the old one, so use it only for accounts that do not have a day yet or for an extra posting the person asked for. Directly-connected TikTok accounts need the posting-consent review in the dashboard's schedule form: when schedule_post answers tiktok_consent_required, or nothing got scheduled because only such accounts are connected, the person picks the time there.
10. Report: weekly_report for views and installs, agent_activity for what the agent decided.

## Rules

- Ask before approve_post, approve_proposal, schedule_post, stop_scheduled_post, reject_proposal or set_posting_mode, unless the person told you to act for them.
- Never switch an app to auto_post without telling the person posts will go live with nothing to check first; it needs confirmAutoPost: true.
- Respect the app's posting mode: Post automatically (the default), Drafts in TikTok, or Approve first. In Approve first mode, agent posts wait in list_proposals.
- Never invent ratings, downloads, testimonials or claims. Use only facts from the app's real screens and its brand bible.
- Works for iPhone apps, Android apps and websites, posting to TikTok, Instagram, Facebook and Bluesky. No AI avatars or fake UI.

## Example request

"What is my agent posting this week? Stop tonight's post and pause the agent until Monday."

"Make 3 slideshows by hand for my app, show me the hooks, and schedule the one I approve for Tuesday at 6pm."

## Free checks before you post

- TikTok Slideshow Checker: https://distribewt.com/tools/tiktok-slideshow-checker/
- Carousel Safe Zone Checker: https://distribewt.com/tools/carousel-safe-zone-checker/
- App Store Marketing Audit: https://distribewt.com/tools/app-store-marketing-audit/
