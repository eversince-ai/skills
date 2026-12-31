---
name: eversince-keeping-content-organized
description: "Organize media as you work. Reuse existing projects, save useful selections in collections and keep related files easy to find."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-keeping-content-organized"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

Organize the work as you do it. The user should be able to open the result, and you can pick up where you left off in a new session.

## Start with the request

Use `get_workspace_overview` to see recent work, projects, collections, statuses and fields. Look at how similar work is organized. If a likely project or collection is missing from the overview, search by name with `manage_projects` or `manage_collections` using `list`. Reuse what fits.

Even in an empty workspace, the first request can tell you enough to start. Make routine filing decisions yourself. Ask when the answer would change the work, for example when two clients have projects with the same name. Get agreement before changing a system the user has set up.

## What will someone want to open again?

**To continue the work**, a project is usually the right place. It can bring the brief, recordings, edits, exports and review links together whether you edit in Eversince or elsewhere. A whole channel may share one project. A single film may need its own.

**To find material together again**, use a collection, with or without a project. Save a selection on request or when there's a clear reason to return to it.

The library holds each item once. Use the same id or ref wherever it belongs. Sometimes a clear name and a link to the source are enough.

## How the same request can lead to different choices

"Make three shorts from this interview."

- The interview is part of a weekly series. Continue in its project. If this is the first episode and the series has no home yet, you can create its project now and describe what belongs there.
- The user has a manual collection called "For review" where several editors put new cuts. Add the exported files there. Those same files can also belong to the series project.
- The user just needs the files and has no existing place for them. Give each cut a useful name and leave it in the library. If the work grows, those items can join a project later.

For cuts edited elsewhere, pass `made_from: [interview_ref]` on the `import_media` call that brings them in (`url`, `file`, `confirm` or `local`). `update_items` adds or repairs the link later.

Of forty street clips, you pick six that capture the neighborhood and use two today. If the series returns there, keep all six together in an existing collection or start one for the neighborhood. For moments inside longer recordings, save source refs and time ranges with `save_document`.

## When the user asks you to organize a workspace

Start with the work already there. Use `search_library` to see what it holds. Where filenames tell you little, use `search_footage` to find a subject and `inspect_media` to see the material. If the request includes planning, use `manage_calendars` with `get` to check the calendar. Ask about clients, channels or routines only when a missing detail affects the setup.

Build the smallest useful structure around actual material. For a new project, use `manage_projects` with `create` and a description. Use `manage_collections` with `add` to file up to 200 items in several collections and projects at once. Add statuses or fields with `organize_items` when people need to track the same thing across items. Follow existing naming and filing choices on the next import.

## What the app offers

- **Collections**. Use `manage_collections` with `list` to find a collection and `get` to inspect its rule and newest items. `search_library` and `search_footage` can search within one. A collection can hold the file exported from a timeline or canvas, or its published preview, live, with `timeline_id` or `canvas_id` on `add`; a collection following a status shows every published preview with it.
- **A selection**. Use `add` for chosen items. This keeps them in existing manual collections. Use `remove_from` only for an intended move. Suggestions include Best work, Raw footage, References, B-roll, Brand assets, Graphics, Music, Drafts, Final.
- **A collection that stays current**. Use a search for a question you need answered once. For a recurring view, use `manage_collections` with `follows`. For example, `{"action":"create","follows":{"source":"generated"}}` keeps generated items together. Check the returned rule. A name alone creates a manual collection. The app suggests Images, Videos, Audio, Documents, Uploads, Generations, Renders, Saved posts, Stock, Favorites, Posted, Scheduled, In ads. Adding to or removing from a status or favorites collection changes the item's status or favorite flag. Other rules take no direct additions or removals.
- **Projects**. `manage_projects` with `add` can place items, timelines, canvases and public links in a project. Passing `collection` adds its current items to a project folder. Later changes to the collection leave the folder as it was.
- **How a new project starts**: the user's own starting folders, and the folder each kind of new item goes into in every project (uploads, generations, previews, exports), both through `manage_settings`. The folders the app suggests: Raw footage, References, B-roll, Brand assets, Audio, Final.
- **Statuses**, the state of each timeline, canvas, card or item, from one list the user can change (`organize_items`). An item's status is the same in every project that holds it, so on items it suits ones under review. `manage_timelines` list and `get_canvas` filter by status, and `get_workspace_overview` counts each status's items, timelines and canvases.
- **Fields**, typed columns: text, number, date, select, multi-select, checkbox, link, each with a description (`organize_items` create_fields).
- **On each item**: a name, a description, tags people search by, field values (`update_items`); **favorites** for the user's picks, **hide** to keep something out of the way without deleting it, **groups** to show related items together (`organize_items` favorite, hide, group).
- **Variations and sizes**: a timeline holds its variations and a canvas its other sizes as tabs (`manage_timelines` or `manage_canvases` create with parent), so the cuts of one video stay together instead of filling a project with copies.
- **Sources**. Use `get_items` to trace a render, cutout or generation back to its recorded sources.
- **Reusable parts**: saved graphics and templates (`manage_templates`, `compose_motion` save_as) and the workspace's own skills, so a look or a method is kept once and reused.
- **Plans and notes**: the calendar and its cards for work ahead, documents for briefs and notes, comments for review.
- **Search over everything**: items by words, tags, transcript or picture; moments inside recordings; duplicates (below).
- **What an item is**: an upload, a generation (any item with a prompt, from any model; `update_items` adds one), a render, stock or a post kept from research, recorded on the item wherever it is placed (`search_library` source).

## Keeping the structure useful

- Follow the names and folders people already use. Add a folder when it helps someone navigate a project. A folder of references for one episode can sit there. References worth returning to across episodes may deserve a collection.
- Use a status for where work stands. If people often look for everything marked Ready, a collection following that status stays current as individual items change. A field can answer a different recurring question, such as which client commissioned each cut.
- Give a new project a short description of what belongs there. For example, "Weekly interviews and the short clips we make from each one. Keep the guest's name in each clip title."
- Use `update_items` for names, descriptions and tags. Keep a selection someone made intact. A new revision can inherit the earlier file's projects without joining its manual collections. Add it to a selection only when it belongs there.

## Keeping context as you work

When a decision will affect future work, record it where it applies, including the reason the user gave.

- "Use take two." Linking the finished cut to its source may be enough.
- "Use take two. I quoted the old price in take one." Record the outdated price in take one's description so you recognize the problem whenever you reuse it.
- "Leave prices out of this campaign because they change every week." Keep that decision in the campaign brief.

Read existing information before updating it. Preserve useful details, update decisions when they change and avoid duplicating information already recorded. Keep private conversation details out of shared records.

## Coming from another tool

Preserve how the user works. A folder called Interviews might contain a series in production or a collection of recordings to draw from. Look at how it is used before deciding. A directory imported into a project can keep its subfolders.

Keep existing review states, metadata and notes in context. An item description can carry a fact about the recording. A note about how to cut one episode belongs with that work. Preserve the original wording and attribution when they matter.

## Bringing media in

- **From the user, any device**: `import_media` link makes an upload page they open on a computer or a phone; `search_library` upload_link lists what came through it.
- **From an outside contributor**: on a paid plan, `manage_file_requests` gives them an upload page of their own, with no account. You or the user add selected files to the library. See `skill-public-links`.
- **From a web address**: `import_media` url. A social post is not an item: its link goes to `research_posts` as account, and `keep_posts` keeps it. A YouTube video has no file to keep: `keep_posts` keeps its thumbnail and link, and `research_posts` transcript_of reads its words.
- **From the user's computer through the desktop app**: `import_media` local with the file's path; it follows cloud sync. cloud_copy false skips automatic sync, though a later action can still upload the file.
- **A whole folder from the computer**: `import_media` local with directory, through the desktop app, in one call that runs as a job; cloud sync and cloud_copy work the same way. Into a project its subfolders become the project's folders (keep_folders false puts every file in one folder); with no project the files come into the library without folders. Files already in the library are skipped, and running it again brings in only what is new.
- **A folder that keeps getting new files** (a camera offload folder, an editor's exports): keep_synced links it to the project: new files are imported daily, one way (files on the computer are never touched), and follow cloud sync unless cloud_copy is false. Calling again syncs it now; `manage_projects` get lists linked_folders, and update unlink_folder stops one.
- **Where items go**. Where supported, `collection` and `project` each accept a name, id or list. Use `project` for an existing project or `new_project` to create one if missing. An external provider's destination link has one destination. A linked folder sends future files to one project. Collections named on the initial folder import apply to that batch.
- **A whole archive** (a channel, an account, a drive, years of folders): `skill-searching-your-backlog`.

## Finding things

- **Items** by words, tags, transcript or what a picture shows: `search_library` (filters by type, collection, project and its folder, status, field, date; sort starred for the user's picks).
- **Moments inside recordings** ("where she talks about pricing", "the shot of the bridge"): `search_footage`, over videos read for search (`prepare_media` search_index starts that read).
- **What changed since last time**: `get_workspace_changes` with the last cursor.
- **Duplicates**: `search_library` duplicates_of.
- **An item's details**, where it came from and its comments: `get_items`.

## Planning work

- **The calendar** for work by day, one per workspace: `manage_calendars`; an item goes on a day attached to a card (`manage_cards`).
- **Cards** for work that is not one item (an idea, a brief, a post with its items and text): `manage_cards`.
- **Pins** put a thing first, for everyone: a project or a folder (`manage_projects` pinned, pinned_folders); an item, timeline, canvas or public link (`organize_items` pin).
- **Comments** for review and questions that outlast the session: `manage_comments`; `get_comments` with waiting_for_me for what is addressed to this agent.
- **A document** for a plan, a brief or notes beside the work: `save_document`, read back with `read_document`.

## What not to do

- Restructure, move or rename what the user arranged without their yes.
- Build more than the work needs.
- Delete anything other than what this agent made or what the user named (`delete_items`). `manage_projects` delete alone removes only the project; with delete_work, delete_items or delete_links it also deletes what nothing else holds; the result counts what went and names renders left in the library (outputs_left) and files kept on a computer (files_left_on_computer).

## Check and hand over

Check the placement result, including any `placement_note`. If needed, open the project or search inside the collection to confirm the right items are there. Check that you can find the source from the result and that any new project's purpose is clear.

Lead with the result. When you created a useful place to return to, include its `app_url` and a short reason to open it. For a workspace setup, summarize the structure and link to the main places.
