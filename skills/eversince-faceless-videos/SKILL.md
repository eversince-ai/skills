---
name: eversince-faceless-videos
description: "Make a faceless video or continue a series with a consistent voice, visual style and episode structure."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-faceless-videos"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

A faceless video tells its story through narration, words on screen and pictures. Follow the user's brief and references. For a series, look for its project and format document with `get_workspace_overview` and `search_library`. Read any saved format with `read_document` before planning the episode.

## The plan

1. Start with the topic. For a new channel with no topic yet, use `skill-social-trends` in a niche the user cares about. Offer ideas for the user to choose from, each with an audience and three episode titles.
2. Follow the format or choose the shape and length (for example, a 9:16 Short up to three minutes or a 16:9 long-form video), voice (recorded or generated) and visuals (footage, graphics, screen recordings, stock or generated media).
3. Follow `skill-explainer-videos` for the script, voice, pictures, captions and optional music.
4. Use `publish_preview` for review. For a series, keep the format current as described below. Use `skill-publishing` when the user wants to publish.

For an open-ended first draft, try a vertical Short with the script on screen, motion graphics and stock. Mention your choices.

## Choosing the topic

The topic is the user's call; what the numbers say, for them to weigh:

- **What pays on YouTube**: finance, business case studies, real estate and software reviews earn the most per view (often several times more); sleep sounds, ASMR, scary stories and compilations earn the least.
- **What stands out**: in one 2026 vendor report of outlier videos (ten times a channel's usual views; one search of about 40 videos per niche, a small sample), finance channels produced them about five times as often as faceless automation channels, which are crowded with near-identical videos.
- **What lasts**: a topic with endless real material (companies, history, how things work, a field the user knows) carries a series; a fad does not.

## Formats that carry a faceless channel

The formats the biggest faceless channels are built on:

- **Documentary and history**: a person, an event or a place told as a story over archive-style pictures, maps and graphics.
- **Business case studies**: how a company won or failed, a narrated breakdown with its numbers on screen.
- **Explainers**: how a thing works, drawn as it is said (whiteboard or motion graphics), finance and technology above all.
- **Lists and rankings**: "5 things", "every X ranked", one item per beat, the best last.
- **Screen-led**: a tutorial or a walkthrough over the user's own screen recordings (`skill-screen-recording-editing`).
- **Text-led shorts**: a story or a list told in words on screen over music or a simple picture; on TikTok, a photo slideshow with one point and its keywords per slide, since TikTok search reads the text.

Pick the format for the audience and the topic, then hold it: the structure, the voice and the look repeat; the topic changes.

## The script and the pace

- **Write the hook first**, then the script back from it: the first seconds make a clear promise, with no channel intro before it.
- **A structure that holds a long video**: the hook, the context, three escalations each bigger than the last, then the aftermath.
- **Re-hook every 30 to 60 seconds** in long form: a question left open, a shift in the pictures, a thread that pays off later.
- **Change the picture every 3 to 5 seconds**: a new shot, a zoom, a graphic; a still that sits under a whole paragraph is where viewers leave.
- **Match the picture to the line.** Stock shows moods and places, not specific things: a named product, a company, a number or a step needs a screen recording, a motion graphic with the name or the figure, or a generated picture made for it. Generic stock under a specific line (typing hands while the voice names a tool) is the most common faceless tell.
- **A voice from a recording works**: the audio of any video the user made can be the narration, with pictures laid over it; `check_timeline` then notes the recording's own picture is never seen, which is the point.
- **Words on screen back up the voice** (a number, a name, a keyword), never the whole sentence repeated, except in a text-led short where the words are the video.
- **On Reels**, shares and saves count most, so an episode that is useful to keep or send does better.

## What keeps it from looking mass-produced

YouTube does not demonetize faceless channels. Its policy on inauthentic content (renamed from repetitious content in July 2025) refuses monetization to content that is mass-produced or repetitive: near-identical videos from one template with nothing original in them. AI voices and generated pictures are fine where the video adds something of its own. What keeps a channel on the right side, and what viewers stay for:

- Original research, a view, a story or a script that someone actually wrote for this episode.
- Pictures that show what the voice says, not loops behind a reading.
- Variety inside the format: a held structure, but each episode's own opening, examples and pictures.
- An AI persona presented as a human expert giving health, legal, money or political advice is the clearest case that is not monetized; a narrator's voice is not a persona.

## Keeping a series consistent

A one-off can stand on its own. For a series, reuse the project or start one if useful. Keep the series format document with the work. If it doesn't exist, create it with `save_document`. Include the voice and settings, length, opening, beats, ending, music, fonts, colors, graphics and caption style. Save reusable graphics with `compose_motion` and `save_as`, and caption styles with `captions` and `save_template_as`.

"No music this episode" applies to this edit. "No music from now on" belongs in the format document. Read it first, then use `save_document` with its `ref`, the returned revision as `if_revision` and the full revised text.

If every episode opens with a different skyline shot, a collection can keep those clips handy for the next edit. Reuse them by ref.

## The check

- The first two seconds say what the episode is about, with the voice and the picture together.
- Every picture shows what its line says; nothing only decorates.
- For a series, the episode feels familiar and has something of its own.
- Captions on for feeds, where most watch muted.

## Handover

- Link to the video with its app_url. Include the format document if you created or changed it.
- Also possible: the next episodes on a schedule (a routine in the user's agent, each reading the format first), a thumbnail per episode (`skill-making-thumbnails`), a Shorts cut of a long episode (`skill-content-repurposing`), the post text for each platform (`skill-publishing`).
