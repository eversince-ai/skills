---
name: eversince-public-links
description: "Design and publish a page: a review, portfolio, brand page or download page. Or request files from someone with no account."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-public-links"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

A public link gives people a page of selected work. A file request lets them send files back without an Eversince account. A single brief can use both. For someone who already has access and wants to work on the edit, share its `app_url` or live preview.

To collect files only, go to **Requesting files**.

## Sending work

1. Start with what the recipient needs to see or do. If a page for the same audience and purpose exists (`manage_public_links` `list`), update it: its address stays the same. For another audience, `duplicate` starts an unpublished copy of the current draft, pending edits included. The copy has no passcode, named recipients, visitor details requirement or expiry, so set the ones it needs before publishing.
2. A timeline or a canvas goes on as its rendered item. Use the intended render if it exists. Otherwise `render_timeline`, `render_clips` or `render_canvas` makes it, and `get_jobs` follows any `job_id`. A live preview follows edits inside Eversince; a public page shows the selected render.
3. For a private draft, set `draft: true`: nothing goes live and nobody is emailed until `publish`, and items can wait. Otherwise creation publishes where permitted. Check `published` before sharing the visitor link. If false, return the editor link (`app_url`) and any remaining step. Name the page with `title`, set any requested access in `permissions` on that first call, and pass `project` if it belongs to one. For a single item, the default layout may be enough.
4. `create` can take the whole page in one call: `blocks` in order, `style`, words and access. To change it later, `update` with `edits` adds, changes, moves or removes single blocks and items and leaves the rest as it is; `blocks` replaces the whole layout. `publish` puts the draft live with the revision you reviewed. An `update` that passes `revision` returns the next one, ready for another edit or for `publish`. Settings such as the title, logo and access apply at once; layout changes wait for `publish`. Each response carries `shown`, the page as a visitor on a computer sees it: the order of the blocks, what each holds, and every item's row, width and shape. `not_shown` lists what is set but will not appear, such as an empty heading or a menu with a single section.
5. For visitor feedback on a paid plan, `allow_comments` through `update` turns on comments, and `style.approvals` adds a decision on each item. Read `reviews` against the exact item, and the discussion with `get_comments` and `link_id`. Visitors can read replies in these threads. A visitor's decision, an item's status and the user's go-ahead to publish are three separate things.

## Requesting files

On Pro and Business, `manage_file_requests` collects files from a contributor without access. For the user's own uploads, `import_media` in `link` mode gives them an upload page.

1. Find the existing request with `list` or create one. `note` says what to send, and added files can go to a project or a collection. A request can start closed with `enabled: false`. Opening it emails any named senders; `emailed` and `not_emailed` say who. `request.url` is the address to share.
2. `get` shows the waiting files. `add` takes the selected `file_id` values in `files` and brings them into the library. The result says which reached the request's destination: one marked in_library_only is in the library but not in its project or collection, failed says why one was not added, and not_started lists what time ran out for, taken by the same call again. Longer lists continue with files_cursor and added_cursor. `enabled: false` ends collection and keeps what is waiting.

## What a page holds

A page is a column of blocks, in the order given:

- **Items** from the library, one block for any kind of item. A single picture or video can stand alone, several can form a gallery and audio plays in a tracklist. PDFs open on the page, written documents, Markdown and plain text can be read there, and CSV and TSV files show a table preview. Other files become downloads. Each item can carry a line under it (note), a size in its row, a download button (off unless asked for) and its short id shown, so a comment can name which one it is about. files lists library items given with it, offered in its details when style.viewer.details is on. A block can draw its pictures and videos at one shape (wide, square or tall), cropped to it or whole inside it, with their names under them: a set that differs in shape then reads as one. It can also put each on a card with its name, details and description, or show one large with the rest as thumbnails under it. The block's fields: align left, center; shape own, wide, square, portrait, tall; fit fill, fit; names, details, length and play true or false; view card, with card_color; layout grid, reel; columns; gap; and for its audio players sound {corners, width, color, gap}.
- **Headings and text**, the text in markdown: links, lists, quotes, code fences. A prompt to copy, instructions, credits, a story around the work.
- **An embed**: a YouTube, Vimeo, Loom, Figma or Spotify address.
- **A button** to any https or mailto address, or with file_ref a download of a library item; it can stay in view while the page scrolls (pinned), or stand on one line with the button before it (beside), whose align the line takes.
- **A call to action** (cta), a card with a heading, text and one button. The button opens url or, with file_ref, downloads an item, such as a PDF guide with its cover. picture_ref adds an image, placed by picture_at: top, left, right, or behind the words with blur none, soft, strong. logo_ref (logo_shape own, square, round) and name (a person, a brand or a web address) stand over the heading. size is s, m or l (l is the page's width, the usual), place left, center, right for a smaller one, align left or center for its words, ground soft, light, dark or a color with text_color and accent, corners sharp, normal, round. style is the button's, and wide runs it across the card. A phone puts the image over the words, and phone takes align and wide.
- **A section**, a part of the page with its own background, width and columns.
- **A divider.**

The page's look is `style`. Every field is optional, and a field left out keeps what the page has. `get` returns only what differs from a new page:

- **Ground and type:** theme (system follows the visitor's setting, light, dark), or colors {background, text, accent} as #rrggbb; null goes back to the theme. font (sans is Inter, serif is Baskervville, montserrat, nunito, mono), and for headings head_font, which also takes bebas and anton. text_size s, m, l. text_weight and head_weight light, regular, medium, semibold, bold.
- **Shape:** width normal for reading, wide for most pages, full for work that runs edge to edge. spacing tight, normal, roomy. corners sharp, normal, round.
- **The top:** header on, off. head_size s, l (the default), xl, xxl. description_size s, m (the default), l and description_space tight, normal (the default), roomy: the line under the heading and its distance; a large heading can take l and tight. head_align left, center. head_top top, lower (starts further down when there is no cover). counts shows the number of items. logo_ref, logo_size s, m, l, logo_shape own, square, round, logo_name (beside the logo over an opened item, and on the page with logo_name_top) and logo_link. by {name, label, picture_ref, url} is the line under the heading that says who the page is from; label is "Created by" unless given. cover_ref, with cover_height short, tall, cover_style sharp, blend (fades into the page) and cover_focus 0 (top) to 100.
- **What visitors can do:** downloads puts a button on every item or takes it off, download on an item sets that one alone, and `shown` marks each item that has it. download_all adds one zip of every item offered for download, approvals needs allow_comments. sections turns level 1 and 2 headings into a menu: jump (links), tabs.
- **In a message:** preview_title, preview_text and preview_ref. Unset, a message shows the heading, the description or first words, and the cover or first item. A page that asks for something first shows only what was set.
- **entry**, the page that asks for a passcode or a name: heading, text (empty for the default line), button, head_size s, m, l, align left, center, logo_ref, logo_size, logo_shape, logo_align left, center, right, background color, cover, picture (with picture_ref), blur none, soft, strong, box card, glass, none, corners, font, colors, ask_name and ask_company required, optional, off, consent (words beside a box to tick).

Heading is what the page says at its top; description is the line under it. Pages are not indexed by search engines.

**Templates** (`saved_style`) are the user's own, from `list`, or built in. review: cards two to a row, with approvals once allow_comments is on. portfolio: a slideshow. files: three to a row with one download button. brand (logos, images, guidelines), brief (task, references, footage) and guide (the result, steps, files) also lay out an empty page: `create` with `draft: true` and no items returns the block ids, and one `update` with `edits` fills them. A place left empty, and a heading with nothing else under it, stays hidden from visitors.

## Designing a page

The settings above make a clean page. For one with its own character, sections, exact spacing, columns, covers, fonts, colors and corners combine into very different pages, and the same call takes all of it.

**Sections.** {type: "section"} starts a part of the page: every block after it, up to the next section, stands in it.

- ground is page, soft (a shade off the page), light, dark or a color. Text and buttons follow it; text and accent set their own.
- columns (1 to 4) sets blocks side by side. Each block says its column; without one it stands in the first. valign lines the columns up: top, center or bottom. gap is the pixels between them.
- width is text (640 px), normal (760), wide (1080), full, or bleed, where pictures touch the edges of the window and words keep a margin.
- top and bottom are the padding inside, 48 px by default. 96 to 160 reads as a pause; 0 lets a row of pictures meet the next section.

**Space.** style.spacing sets the whole page: tight, normal or roomy. space on any block is the exact pixels above it. By default a heading stands 14 px over what it introduces, and 48 px separates it from what came before.

**Pictures.** In a grid, an item's size is its share of the row. Wide and square items take the whole row at l, half at m, a third at s; an upright one takes half, a third or a quarter. Alone in its block, a wide item is the full width, two thirds or a little under half. columns on the block sets the number per row whatever the sizes, and gap the space between them, down to 0. Mixed shapes given one size stand whole in rows of one height that fill the width, taller at l than at s; shape crops them to one format instead. A video shows its length, and its play button when pointed at; play: true keeps the button on. A reel shows one large item with thumbnails under it.

**Headings.** level is the structure and feeds the menu. size is the look: s, m, l, xl, xxl.

**On a phone** the page adapts by itself: columns become one, more than two pictures in a row become two, space and padding over 64 px come down to 64, and type scales. phone on a block holds what should differ there: phone: {align: "center", size: "m", space: 24, layout: "grid", columns: 2, gap: 8, shape: "square", fit: "fill", names: false, details: false, pinned: true, top: 40, bottom: 40}, where it has them. style.phone does the same for spacing, head_size, head_align, text_size, logo_size and cover_height. get returns phone only where something differs; null on one setting, or on phone, goes back to the computer's. show: "phone" or "computer" keeps a block to one of them.

**Buttons.** style is filled, outline or plain (words alone, with no fill or border). font and weight set its words; unset, they follow the page. Its color is the page's accent, or the section's.

**An opened item.** style.viewer: ground page, light, dark, blur (the item itself), strip (thumbnails under it) and name (its title in the library, which visitors can read, off unless true). by_name puts the name from by beside its picture there. details adds a panel, off by default, with the item's note, its attached files and any facts chosen: type, dimensions, length, size. With it on, a note is read there and not under the item, unless notes is true.

**Three examples**, each a different page from the same material:

- **Editorial.** head_font serif, head_size xxl, corners sharp, a warm background color. A short text, one wide film, then a dark section with columns 2 and valign center: heading, text and button in the first, a portrait in the second. A bleed section with three pictures at gap 0.
- **Lookbook.** width full, counts off, spacing roomy. Large single pictures, each followed by a two-column section with a small heading and a few words. Every section on its own ground.
- **Drop.** Dark colors, one bright accent. head_font anton, head_size xxl. A reel, then columns 6 with gap 6 and phone: {columns: 3}, then a button, pinned.

`shown` gives the structure, not the look. Where a browser is at hand, opening `link_url` at computer and phone width shows the page itself; a passcode page or a draft opens in the editor at `app_url`, which has a phone view.

## Open, or with more

A page is open by default and complete that way: anyone with the link sees it, and it costs nothing to make or to open. A paid plan adds, each a choice:

- **Comments from visitors** (allow_comments), read back with get. With style.approvals each item also takes an approval or a request for changes, read back as reviews.
- **A passcode**, **an end date**, **a name and email before the page opens**, or **only the emails you name** (permissions). Named recipients get personal links by email (`invite` returns one, or sends it again). style.entry sets what the page that asks for them says and how it looks (a heading, a line, a logo of its own, colors, a picture behind it) and whether a company or a consent box is asked for. Its picture and logo show before the page opens.
- **Numbers** (paid): get returns how often the page was opened and by how many people; activity lists each person who left a name and email and each download, naming who downloaded which item where name and email are asked for.

A name and email suits a page where the user wants to know who came, such as a guide or a set of files given to an audience. An open page is the quickest to pass on.

## A link over time

- The link stays the same while the page changes: update, then publish.
- address puts a chosen name in front of .eversince.site (acme), with a path after it where one name carries several pages (acme/spring-launch). The address before it redirects there; null brings the random one back. regenerate_link gives a new random address and ends the old ones. File requests take both. undo with link takes back the last change made through the tools, and redo puts it back. It refuses once the page was edited in the app since. reset puts back the live page. unpublish takes the page down and keeps it; delete removes the link and its activity, never the media.
- Use `list` to find the link again. Changing a collection's membership leaves the page's selection intact.
- An item that is only on a computer is uploaded when the call comes through the desktop app on that computer, and listed in uploaded. One no visitor could open refuses a create that goes live or a publish, and names it; a draft leaves it off and lists it in local_only or skipped.
- A page switched off with `enabled: false` stays off when changes are published to it. `enabled: true` opens it again.

## Examples

The same footage can serve several purposes. Each request calls for a different selection.

- **“Send the client the new cut so they can check the ending.”** Lead with the cut and a short question about the ending. Visitor comments on paid plans can point to a specific moment.
- **“Send the editor the brief and give them somewhere to upload the cut.”** Put the brief first, separate references to watch from footage to download, and include only the source files meant for the editor. A button can point to the file request's general address. Access is set on each separately, and personal invitation links stay out of shared buttons.
- **“Give sales the latest launch files.”** Look for an existing sales page first. Group approved clips, stills and copy by use. Updating that page keeps the team’s existing address.
- **“Give partners our brand kit.”** Logos, product images and guidelines under their own headings, each offered for download. `style.download_all` adds one button for everything. The address stays the same when a logo changes.
- **“Show my audience how I made this.”** Pair the result with instructions, examples and any files the user wants to share. A custom skill can be shared as instructions or a Markdown file. A link to the page can go out through an automatic reply (`skill-inbox-and-auto-replies`).
- **“Put together a portfolio for prospective clients.”** Lead with a reel or a single strong piece, then a gallery with short project notes, and close with a call to action. It can stay a draft until the user wants it live.

## The check

- Everything meant to be on the page is on it: nothing in local_only or skipped, and each timeline or canvas there as its finished render, with no missing media.
- `shown` reads in the order you meant, rows are full where they should be, and `not_shown` is absent or expected.
- The first thing a visitor sees is the thing the page is for.
- Downloads are on only where the user wants items taken; `style.downloads` turns them on or off for the whole page, and `style.download_all` adds one button for every item offered. A file with no viewer on the page (anything but a picture, video, audio, PDF, written document, Markdown, plain text, CSV or TSV) is offered as a download, so it is left off when the user wants viewing only.
- For a page that went out, `get` with `layout: "published"` shows what visitors see now: the selection, the access and the download options. An existing address can still show an earlier cut until the draft is published.

## Handover

- A page prepared for review: its editor address (`app_url`) and what is on it. Nothing is live yet.
- A page that went out: `link_url`, what is on it, who can open it, and who was emailed (`emailed`, `not_emailed`).
- A file request: `request.url` and where added files go.
- Also possible: a cover, colors and a logo from the brand kit, a second page for another audience, comments or a name and email on a paid plan, the page's numbers read later.
