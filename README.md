# Welder: TikTok, Instagram & YouTube Autoposting

## Make it here. Post it everywhere.

Make a post in your AI chat and Welder puts it on TikTok, Instagram, YouTube, Facebook Pages, Threads, Bluesky and X — now or at a time you choose.

Turn a photo or video into a post, write a text post, or plan your week in one conversation. You see every post before it goes live. Review available performance and prepare replies without leaving the conversation.

### One message. Your accounts.

Ask your assistant to post a Reel, upload a Short or share your photos. Welder connects it to your TikTok, Instagram, Facebook Page, YouTube, Threads, Bluesky and X accounts. Review the content and let your assistant handle the steps.

### Get ahead of your next post

Build a content plan with your assistant, then schedule the posts you approve up to 30 days ahead. Keep creating while Welder gets each post out at its scheduled time. Stop a pending post when plans change.

### Make more of what works

Ask which posts people responded to and what to try next. Your assistant can read available post metrics, compare measured results and turn them into your next creative brief. Read comments and prepare thoughtful replies on supported networks.

### Keep your content moving

Creators can share a finished video without switching between upload screens. Small businesses can plan a week of posts from one conversation. Social media managers can publish to the right profiles and check each result. Builders can connect an existing content workflow to their audience.

Welder provides the connection, posting, scheduling and account data. Your assistant helps prepare the content. Recurring agent tasks use your host's scheduling feature when supported and requested; Welder schedules individual posts rather than agent runs.

## Start with a goal

- “Write a post about my business and share it on Facebook and Threads.”
- “Post my photo to Instagram with a caption you write.”
- “Plan 3 posts for this week and show me each one before it goes out.”
- “Post this video to my TikTok and Instagram with the caption we just approved.”
- “Which of my posts got the best response this month? Give me three ideas to test.”
- “Show the comments on my latest video and draft replies in my voice.”
- “Cancel tomorrow's scheduled post; the offer has changed.”

## Connect Welder

Add the plugin to your assistant, sign in to [Welder](https://weldergtm.com) or create an account when you connect, and connect your social accounts when a post needs them. Provider sign-in happens on the network's own website. You do not share social passwords with your assistant.

Attach a photo or video in the chat and your assistant passes it to Welder; coding apps upload local files directly. One post can carry per-network captions through `options.<network>.caption`. YouTube visibility defaults to public when the account allows it; for TikTok, your assistant asks who can see each video. Your assistant can use the options you approve.

Read access supports context, account lists and stored performance reports. Uploading, connecting accounts, posting, canceling and deleting require publishing access. Refreshing post metrics and reading comments also require publishing access because they may update state or consume account usage. X posting and comment reads require the appropriate X entitlement. Account and format support depend on each network's permissions. Some analytics and comment permissions remain unavailable; Welder identifies missing data rather than reporting it as zero. Live-post deletion is supported on X and Bluesky, and on YouTube and Facebook where the connection allows it.

## What Welder adds

Welder is a publishing service for AI assistants, not a thin proxy to network APIs.

Publishing on TikTok, Instagram, Facebook Pages, Threads and YouTube is open only to developer apps that pass each network's own review, and X needs paid API access. A person cannot simply plug these APIs into an assistant. Welder has been through those reviews, so people only sign in on each network's own site.

On top of that access, Welder provides:

- **Checks before posting:** `validate_post` tests media, duration, caption length and account access against each network's rules, without publishing anything.
- **One request, many networks:** a single post can go to several networks and accounts, with a different caption per network.
- **One scheduler:** approved posts can be scheduled up to 30 days ahead across all networks, and pending ones can be canceled.
- **Publishing that survives failures:** every network gets its own queue entry with saved progress and resumable uploads. Retrying with the same `idempotency_key` never creates a duplicate. If a network loses a response, Welder checks whether the post went out instead of posting again.
- **Media handling for chat:** photos and videos attached in the chat reach Welder with no separate upload step for the person, and images are prepared for each network's format.
- **Results across networks:** post metrics and supported comments in one place. Data a network does not share is reported as missing, never as zero.
- **Account safety:** network tokens are encrypted on Welder's servers and never reach the assistant. Access is scoped, a person can grant read-only access, and tools that publish are marked so the host asks first.

## What the plugin sends and runs

This package contains readable instructions, connection metadata and brand images. It contains no executable server and starts no background process. On a tool call, your host sends the requested content, media references, account selection and options to Welder at `weldergtm.com`. Welder stores and processes them through its service, then sends an approved post to the selected connected social platforms through their APIs. Direct uploads go to Welder's Supabase storage through a short-lived destination returned by Welder. Welder may fetch a public HTTPS media URL when you request an import. Credentials and media upload destinations are never bundled in this repository. OAuth discovery uses `https://weldergtm.com/.well-known/*`; registration, consent and tokens use `https://weldergtm.com/oauth/*`, with `read` and `publish` scopes.

Original media is normally kept for seven days; a scheduled post keeps it until seven days after its scheduled time. Post history retains the caption, metadata and one small cover image while the workspace exists. Available metrics and comments come from connected networks; their privacy policies also apply. Your assistant can use them to prepare recommendations, without guaranteed reach or growth.

[Support](https://weldergtm.com/support) · [Help](https://weldergtm.com/docs) · [Privacy](https://weldergtm.com/privacy) · [Terms](https://weldergtm.com/terms) · [Data deletion](https://weldergtm.com/data-deletion)

The package instructions and configuration are MIT licensed. Welder's name and visual identity remain the property of their owner. The hosted service and private server implementation are not distributed by this package.
