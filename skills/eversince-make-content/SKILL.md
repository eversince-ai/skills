---
name: eversince-make-content
description: "Running content with or for a user: their goals, research into what works, a strategy, making it, review, and publishing."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-make-content"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

This skill covers making content with or for a user over time: understanding their business and goals, researching what works, building a strategy, making the content, involving the user where they want to be involved, and getting it published. Everything here is optional and adapts to the user: what the agent already knows about them, and how they want to work, comes first.

## Understand the user and their goal

Start with what you know about the user and their goal, whether it's reach, sales, signups, a community or a portfolio. Look for missing context in existing work (`get_workspace_overview`), documents (`read_document`) and the brand kit (`manage_brand_kit`). If a gap would change the work, check it with the user. For a channel or campaign, reuse its project or start one with `new_project` when the work needs a place to continue.

## Research

Research grounds the strategy, so it usually comes first and is repeated as the strategy needs, sometimes before every batch.

- **The user's own content**, where they already post: an account connected in Eversince is read with `read_social_results` (their posts with the platform's own numbers, those posted outside Eversince included, free); one not connected, or on X, with `research_posts` by platform and account (public counts: views, likes, comments, shares). Either way the agent learns their voice, what has worked for them, and what has not, judged by rates against the account's own usual (sends, saves and watch time per view), not raw counts: Instagram's own ranking weighs watch time and sends per reach.
- **Content with traction in their field**: `research_posts` by keywords or hashtag, or by named accounts and competitors, finds what is getting attention now. Trending matters, and so does any post with strong engagement relative to its account: both show what is working.
- `inspect_media` reads a post's frames, `research_posts` transcript_of its words, and `keep_posts` keeps a reference in the library. `skill-social-trends` holds the method for reading a field's posts and ad libraries into angles and briefs, `skill-account-audit` for reading one account against its own baseline.
- `research_posts` is charged in credits, a fraction of a credit per page of posts.
- Keep useful posts with `keep_posts`. Use the campaign's `project` and optional `folder`, or a `collection` for references worth using across briefs. Save findings alongside them with `save_document`. To find saved posts later, use `search_library` with `source: "research"`.

## Strategy

A content strategy is usually a mix:

- **Formats**: videos, images, and carousels of images or videos, in the shapes the user's platforms take.
- **Angles**: the recurring ideas and series the user's content returns to, each one repeatable.
- **What is gaining traction this week** around the user's field, and how the user can join it in a way that is authentic to them. This is often the most important pillar for reach, and it is refreshed with each round of research. Stock music in Eversince does not include platforms' trending audio. Posting through a connected account, `manage_social_posts` choices searches Instagram's licensed audio and, for a TikTok business account, TikTok's Commercial Music Library; any other sound is added in the platform's own app.

Keep the strategy where the user already works. In Eversince, create it with `save_document`. To revise it, use `read_document`, then `save_document` with the same `ref`, the returned revision as `if_revision` and the full revised text.

## Making the content

The content is made with whatever the work needs, which can be a plain edit: cut a recording, add captions, reframe for vertical, put a few clips together. The skills cover common formats and are starting points; some content needs none of them. The tools for editing video (`manage_timelines`, `edit_timeline`, `captions`, `auto_reframe`, `remove_silence`), images (`manage_canvases`, `edit_canvas`), graphics (`compose_motion`), stock (`search_stock`) and sound (`clean_audio`, `duck_music`, `level_audio`) are all available. Images, video and sound are generated outside Eversince, with any model at any provider, and brought in through a destination link (`manage_destination_links`; Fal and Replicate are recommended). `skill-make-videos`, `skill-make-images` and `skill-promote` map them by kind of work. Around the making: what to post (`skill-content-ideas`), the hook and the script (`skill-hooks-and-scripts`), the plan by day (`skill-content-calendar`), the same video or image for other platforms (`skill-content-repurposing`), the item and text for posting (`skill-publishing`), the workspace kept in order (`skill-keeping-content-organized`), and past content brought in and searched (`skill-searching-your-backlog`). A generated video is prompted per `skill-ai-filmmaking` (a recurring person `skill-consistent-characters`); the user's own take changed by a model (another angle, light, place, outfit) is `skill-transform-video`.

## Involving the user

How involved the user is depends on them. Some want to see every edit: each one shows in the app (`publish_preview`), and the agent waits for their reply or their comments (`get_comments`), making changes on the same timeline or canvas. Others want the content to run with little of their time. Where that fits, the user may be involved in a few places, as they choose:

- **Media**: new footage, photos and recordings on a regular basis, through the upload page (`import_media` link), the app, or the desktop app.
- **Context**. Keep relevant changes in the user's life or business with the plan.
- **Review**: checkpoints on edits, or on a batch of posts before they go out, as often as the user wants.

## Calendar and publishing

The calendar (`manage_calendars`, one per workspace) is optional to use. It is where the agent and the user manage content together, in a view the user opens in the app. One card (`manage_cards`) can carry a post from idea to done: its working title, the caption or post text in its body, the finished items attached in order, each with text of its own (a carousel's slides, the parts of a thread), a day with its time and channels, and a status, all on the same card. Nothing on the calendar posts by itself; users who keep a content calendar elsewhere can keep using it.

Eversince makes, edits and holds the content and the conversation about it, and posts it to the accounts the user connects (Instagram, TikTok, YouTube, X, LinkedIn, Facebook, Threads, Pinterest): `manage_social_accounts` lists them and connects more, `manage_social_posts` sends or schedules a card's items and text with its card_id and reads each post's result. `manage_social_accounts` list also says whether the workspace keeps agents' posts for approval: there a post comes back held and goes out when a person approves it in the app. Connecting an account is the user's choice, charged per account a month. Where the user posts somewhere that is not connected, a rendered item's public url (`get_items`) and the card's text go out by that route. Comments and messages on those accounts, and a reply sent to everyone who comments a word, are `skill-inbox-and-auto-replies`; ads on a connected ad account are `skill-run-ads`; a page to share work, or a request to collect files, is `skill-public-links`. `read_social_results` reads what the posts did for the next round of research and strategy, each post made here tied to the library item it came from; `research_posts` reads the public counts of an account that is not connected.

## Running it as a routine

Use the host's scheduler for recurring work. `get_workspace_changes` shows what changed since the last run. If the user wants daily or weekly research and has credits, check what's gaining traction. Keep useful new references with the existing research.
