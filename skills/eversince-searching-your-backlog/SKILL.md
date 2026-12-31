---
name: eversince-searching-your-backlog
description: "Find moments in past work, search recordings and transcripts, and save useful selections for future edits."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-searching-your-backlog"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

Start with what the user wants to find. A line they remember, a set of shots for the next edit and every mention of a subject across a channel call for different searches. The user's brief, references and brand take precedence.

## The plan

1. Check what is already available. Use `get_workspace_overview` for recent work, projects and collections, then `search_library` to find the items. Follow the user's existing organization.
2. Search the relevant material where it is. If the source is missing, bring in the smallest set likely to answer the request. Ask when the choice of source or date range would change the answer.
3. Check each promising match in context. Give the user the source and exact time. If the search is incomplete, say what remains to be covered.
4. Keep useful selections and decisions where the next edit can use them. Leave the original items in place.

## Bringing it in

For files already in the library, `get_items` shows what has been processed. Use `prepare_media` for any missing transcript or search index the task needs, up to 20 items per call. For material elsewhere, use the route that fits the source.

- **Files on the computer**, including a Google Drive or Dropbox folder synced there by its own desktop app: `import_media` local through the Eversince desktop app, with directory for a whole folder in one call (a job that skips what is already in the library, so running it again brings in only what is new) or the paths for single files. Either is read where it sits, and transcribing and indexing run there, at any size. Cloud copies follow the workspace's sync setting, on by default, while the storage has room; with them the backlog is searchable from other devices and agents. A large backlog can fill the storage: `cloud_copy: false` skips automatic sync for the import, and it is searched by what is shown and said through the desktop app.
- **TikTok and Instagram**: list the user's posts with `research_posts` (account, order latest) a page at a time, with `cursor` for the page before, back to the date the user set. Bring in the posts wanted with `keep_posts` (up to 20 images and videos per call, within two days of the pull, a TikTok video within hours); their videos land in the library.
- **YouTube**: list the channel with `research_posts` (source youtube, the channel as account), a page at a time back to the date set. Its videos cannot be brought in from a link, but their words can: `transcript_of` on each video's link reads its transcript (a page each), enough to search the whole channel by what was said. Videos to cut from come in as files the user downloads from YouTube Studio and adds.
- **A public Google Drive or Dropbox file link**: `import_media` url. A private file or folder comes in through the desktop app (directory) or as files the user adds (`import_media` link opens a page they drop files onto, from a phone too).

Know the cost before anything runs: the pages listed, the transcripts read, the hours of video to transcribe and index (cloud processing), with `estimate_cost` where it applies. A large backlog can run in parts.

## What is worth keeping?

- **One moment.** If the user asks where a guest said something, a link to the recording and the exact time may be all they need.
- **A selection of files.** If you find twelve useful shots of the factory across several shoots, you can add the original items to a collection with `manage_collections` add. Two might go into today's edit. The rest are ready for the next one.
- **A selection of moments.** A collection holds whole items. If the twelve shots are passages inside long recordings, save a list with `save_document`. Give each passage its source, date when known, start and end times, and a line about what happens there. Link to the moment when possible.
- **Ongoing work.** Keep the shortlist with the production it serves. Reuse its project or start one if the work needs a place to continue. A linked folder that keeps importing new files needs one project. A search can span the library regardless of how the files are organized.

## Searching it

Use `search_footage` with a query for what is said or shown. To narrow the search, choose a collection, a project with an optional folder, or specific item refs. A query with `index: false` checks what is indexed already. Check the coverage before drawing a conclusion. When the request needs more material, account for indexing costs where applicable, follow any jobs with `get_jobs` and search again.

Matches give times in the original recording. Check the surrounding footage with `inspect_media` or read the surrounding lines with `transcribe_media` using `refs` and `window`. Narrow the span to the actual quote or shot. Check `also_in` for other copies of a match.

For "every time we mentioned this", ranked matches are a starting point. Read the transcripts of all recordings in scope with `transcribe_media` using `refs` and `format: "lines"`. Continue from `next_start` for long transcripts. For saved transcript documents, list all documents in scope and read each with `read_document`, following `next_cursor`. Account for missing or partial transcripts.

## Example: searching a YouTube channel

For a question about what the user said on their channel last year, first check for recordings or transcripts already in the workspace. For the missing period:

1. Use `research_posts` with `source: "youtube"`, the channel as `account` and `order: "latest"`. Follow `next_cursor` as `cursor` back to the start of the period. Count the pages and transcript requests when estimating credits.
2. Use `research_posts` with `transcript_of` set to each relevant video link. Record gaps where captions are missing or `cut_at` indicates a partial transcript.
3. If the user will return to the archive, save each timed transcript with its title, date and link in a document. Use the existing project or collection where appropriate. Each document holds up to 200,000 bytes. Split longer transcripts at a timed line and keep the source link in each part.
4. Find saved transcripts with `search_library` using `type: "document"` and a query. Read the matching passages with `read_document`. Link to the video at the time of each quote. Editing the footage requires the source files.

For a recurring import, keep a short record of the source, dates covered and gaps. On the next pass, check for new material and revisit the gaps. Read the record before updating it with `save_document` using its `ref` and `if_revision`.

## Choosing what to bring back

Before reusing material, check what you already know about the strongest matches. Use the recording's reference from `search_footage` with `get_items` to read its description, fields and status. When relevant, check previous feedback with `get_comments` and the project brief with `read_document`.

Consider why a shot was previously left out. A recording that quotes an outdated price may still work as silent B-roll. A shot withheld from a teaser to save the reveal may be exactly what you need for the launch video.

- **What people usually want back**: a line they said that makes a clip or a quote card; B-roll found by place, mood or action ("the city at night", "hands typing"), which newsrooms search by meaning rather than by file name; a proof point (a number, a result, a customer's words) for a new video or post.

- **Start from what worked**: the posts with the most views, and also those with the most comments, saves and shares; a lively discussion on modest reach often holds the better idea. `research_posts` returns each post's numbers; an account connected in Eversince reads its own free (`read_social_results` posts).
- **Evergreen first**: tutorials, demos, explanations and interviews age best. The test is whether the point still helps someone who never saw the original.
- **Natural breakpoints**: a long video with several topics, or a clear turn, gives stand-alone moments of 30 to 60 seconds for short-form (`skill-clipping`).
- **Check before reposting**: facts, prices, names and product screens may be out of date; update them or add a line that dates it.

## A supercut

Every moment on one subject, cut together. Find the moments as above, read each in its surrounding lines, then place them on one timeline in the order that builds the point (`manage_timelines` create with `clips`, each {ref, source: [start, end]}). Mark each with its recording and date (addMarker kind note). From the assembly on, edit it as any video (`skill-raw-to-final-cut`).

## Handover

Lead with the answer and link to the strongest matches at their source times. If you saved a selection, link to it. For an archive import or an exhaustive search, summarize what you covered and identify gaps so the next session can pick up there.
