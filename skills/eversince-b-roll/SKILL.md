---
name: eversince-b-roll
description: "Covers over any recording: where a cover earns its place, real footage and pages before stock, placing it, and the checks."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-b-roll"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

B-roll is what the viewer sees while the voice carries on: the thing being named, the page being quoted, the place, the person, the result. It does three jobs: it shows what words alone cannot, it hides a join in the speech, and it changes the picture often enough to hold attention. The best covers are real, specific and readable at a glance; a generic shot under a specific sentence is noise, and the viewer notices. This skill plans, finds and places covers over any recording: a talking head, a podcast, an explainer, a vlog, a short. The format's own skill holds the rest of that edit. A brief, reference or style from the user outranks every default here.

## The plan

1. Read the whole transcript and mark the spots, each with its whole span
2. Unless the user named the shots, leave the plan as notes for the user to pick from
3. Find each cover, real material first, and bring it in with its source recorded
4. Place it: full frame, beside the speaker, or over their shoulder
5. Sound, entrances and exits
6. Check every cover against the words, then hand over with the sources listed

## Where a cover goes

Read the whole edit first (`get_transcript`), not line by line: an analogy, a walkthrough or a list is one thought, and a cover that drops halfway leaves the second half bare.

A spot earns a cover when a picture gives the viewer something listening does not:
- the thing named and not visible: a product, a screen, a place, a person introduced, a company
- a post, headline, article or chart being quoted or described
- a number worth seeing, a before and after, a step the viewer must follow
- an analogy or a mechanism worth showing
- a join in the speech that needs hiding

What stays on the speaker: the roadmap ("today I'll walk you through"), the lines into and out of a section, rhetorical questions, asides, a quick list of passing examples, and any line where the face is the point (the joke, the confession, the reaction). A strong moment on camera is better left alone.

**Literal or complementary.** Where the viewer could ask "what is that?", show the thing itself. Where they already understand the words, a complementary picture can carry the feeling instead (the empty office under "we almost shut down"). Mostly literal reads as on the nose; mostly abstract reads as filler. A cover over a join is best literal: the viewer expects to see what is being talked about, so the cut feels motivated.

**The span is the thought.** A cover starts on the first word of the line it illustrates and runs until the thought lands, never a fixed few seconds: about 3 to 6 seconds for a quick reference, 8 to 15 for a worked example, 15 to 30 for an analogy or a list built as a sequence of shots. A thought with two halves (the setup, then the contrast) takes one long cover, or two covers with a real beat on the speaker between them.

**Rhythm.** In a creator's video something changes on screen every several seconds (a cover, a punch-in, a layout), with the speaker on camera most of the runtime, about four fifths by default. That is a rhythm, not a quota: on a stretch with nothing real to show, a punch-in keeps the pace and no filler card is made up. A lesson or a course covers less, a short covers more and faster.

**Planning before placing.** When the user asks for B-roll without naming shots, each spot goes on the timeline as a note (`edit_timeline` addMarker kind note over its span, the shot in one plain sentence: "The real headline from the article, beside the speaker"). The user picks; only the picked ones are made.

## Finding the cover, real material first

In this order, the first that fits:

1. **The user's own material.** Their footage, screen recordings and photos: `search_footage` by what the moment shows or says, or with `like` (a moment of a video or a picture) for a shot that matches one already in the edit; `search_library` for the item. The real product, the real place and the real interface come from here, never a model's redraw.
2. **The real thing from the world.** What was actually said, shown or published:
   - the article, post or page being quoted, as a capture of the page itself (below)
   - the official video or press images of a product, a launch, an event
   - a photo of a person or place, preferably from a source that states its license (Wikimedia Commons lists one on every file)
   - a short clip of a public moment the speaker is describing (a keynote, a match, an interview)
   Found with the agent's own web search. A direct file link comes in with `import_media` mode `url`. A page capture, a clip cut from a video platform or anything else made with the agent's own tools comes in as a file (mode `file`, `presign`, or `local` through the desktop app). Where the agent cannot fetch it, the user can drop it in (mode `link`).
3. **Stock**, for the general and the atmospheric (`search_stock` kind video or image, `orientation` to the timeline's shape), brought in with `import_media` mode `url`; its `credit` line goes with it. Stock that could belong to any company under a specific claim is worse than the speaker's face.
4. **A graphic**, for a number, a comparison, a mechanism or steps that arrive one by one on the words: `compose_motion` (`skill-motion-graphics`, `skill-motion-overlays`). A single number or short phrase on a card is the last resort, brief (about 2.5 to 4.5 s) and arriving on the word itself.
5. **A generated picture or shot**, for a metaphor, an illustration or a concept no camera could film, generated outside Eversince with any image or video model and brought into the library (`manage_destination_links`; Fal and Replicate are recommended). It never stands in for a fact: no generated product, person, headline, chart, post or evidence.
6. **The speaker's face**, when none of these adds anything.

**Honest sourcing.**
- Every brought-in cover carries its source in its `description`: the page address, the author, and the license where one is stated. The handover lists them.
- A post, quote, number, count or chart is shown as it really is, never typed from memory or invented. One that cannot be verified quickly is left out: a photo of the person, the face, or a note saying what to find.
- Someone else's video, a broadcast, a film or a news clip belongs to its owner: keep it short, credit it, and name it to the user as something to clear before posting.

## Captures of pages and posts

A real page is proof; the same words in a typed box are only a claim. A capture earns its place only if it reads on a phone.
- **Narrow, not shrunk.** A page captured at a narrow width (about 480 to 560 px, a phone-sized column) wraps into large text. A wide desktop page shrunk into a card becomes unreadable.
- **Whole enough to recognize.** The masthead or the account, the date, the headline and the opening lines, cropped of browser tabs, sidebars, ads and the cursor. A post keeps its own counts (likes, views, replies); never a thin strip of a headline alone.
- **The contrast that pops.** A light page over dark footage, a dark one over very bright footage.
- **The words being read.** A highlight follows the passage as it is spoken, built on the capture itself (`skill-motion-graphics`, a finished picture animated in place).
- **Several sources on one point**: the layout holds still and only the picture inside it changes.

## Placing it

- **Above the speaker.** The cover goes on a track above the recording (`edit_timeline` addTrack, addClip with its span), the speaker's clip untouched underneath: the voice runs through, and taking a cover out is a removal.
- **Full frame** for real footage that needs the whole picture, a page being read at length, a demo, a dramatic payoff. Past about eight seconds full frame a video turns into a voiceover; a longer span keeps the face in view.
- **Beside the speaker** for posts, articles, charts and anything the speaker reacts to: `apply_layout` `split-h` (or `split-v` on a vertical timeline), the speaker's clip split at the cover's edges (`edit_timeline` splitClip) so only that stretch is laid out. `auto_reframe` frames the speaker in their half with headroom.
- **Over the shoulder** for a single capture, a portrait or a logo: the picture as a card in the open side of the frame, large enough to read (about 40% of the frame's width for a page), with a clear edge or shadow against busy footage, built as a graphic with an `image` control set to the item (`skill-motion-overlays`). The speaker's face, microphone and hands stay clear.
- **A picture in picture** keeps a reaction on screen while the cover takes almost the whole frame (`pip-` layouts).
- **Stills move or change.** A still unchanged past about 4 to 5 seconds goes dead: a slow push (`edit_timeline` cameraMove slow-push) or a cut to the next picture on a spoken beat.
- **No flash of the face.** Leaving one cover, showing the speaker for half a second and cutting into the next reads as a mistake: keep the covers continuous, or stay on the speaker long enough to be a beat.
- **The return is clean.** The cut back to the speaker lands on the payoff (the number said, the point made, the laugh), and the speaker's framing does not jump or zoom in the first seconds after a cover ends.

## Shots in a sequence

- About 2 to 4 seconds a shot in a sequence of real footage; under about 2 seconds a shot cannot be read, except in a fast montage meant as rhythm.
- Wide, then closer, then a detail, the way a scene is shot; a cut on a movement (a hand, a turn, a door) hides itself.
- The same clip is not used twice in a video, and one clip does not run past about 10 to 12 seconds.
- Covers from many sources are brought toward the main footage's look (`skill-color-grading`); a capture of a page is left as it is.
- A 16:9 shot under a vertical timeline is framed on its subject (`auto_reframe` `view`), and stock is searched in `portrait` for a vertical cut.

## Sound under covers

- A cover's own sound is off (`edit_timeline` updateClip volume 0) unless its sound is the point.
- A clip whose sound is the point (an interview line, a crowd, a product's click) leads in by about a quarter to half a second before its picture, and the voice track dips under it with volume keyframes; the speaker's next thought can run over its tail.
- A music bed can drop out for a second or two on a punchline or a twist and come back on the next beat.
- No sound effects on covers unless the user or the style asks.

## The check

- `inspect_timeline` with `sheet: true`: every cover reads at a glance at phone size, nothing frames off the speaker's face, no black edges or slivers around a cover.
- `inspect_timeline` with `span` across each cover's entrance and exit: it lands on the word, runs through the thought, and no frame of another shot flashes at either edge.
- Each cover against the words around it, especially after a trim moved things: the picture matches the claim (the right product, the right date, the right person).
- One `check_timeline`: `ok` true is the pass, and each warning in `issues` is still read.

## Handover

- The edit in the app (`publish_preview`).
- The covers listed with where each came from, and the ones to clear before posting (someone else's clip, a photo without a stated license).
- Spots left as notes, each saying what would cover it (a shot to film, a page to find).

## An example plan: covering a ten-minute talking-head video

1. get_transcript {timeline_id}: the spots, each with its span
2. edit_timeline {timeline_id, operations: [addMarker {kind: "note", the shot in its label} over each span]}; the user picks
3. search_footage {query} and search_library for each picked spot, then web search for the real pages, photos and clips; search_stock {kind: "video", query} for the general ones
4. import_media {mode: "url", items: [{url, description: what it is, the source address and license]}]}, or the captures as files
5. edit_timeline {timeline_id, operations: [addTrack, addClip per cover over its span, updateClip volume 0 on each]}
6. apply_layout {timeline_id, layout: "split-h", ...} for the side-by-side stretches, after splitClip at their edges
7. inspect_timeline {timeline_id, sheet: true}, then span across a few entrances and exits; check_timeline {timeline_id}
8. publish_preview {timeline_id}, with the list of sources
