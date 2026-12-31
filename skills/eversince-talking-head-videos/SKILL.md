---
name: eversince-talking-head-videos
description: "One person to camera: the keeper take of each restart, pauses and fillers, punch-ins, B-roll, chapters and the end card."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-talking-head-videos"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

A talking head is one person, one camera and a script or a set of points, recorded in takes. The
structure exists; the edit keeps a viewer through it: restarts and fillers gone, the pauses at the
pace of speech, the sound at a level a phone plays well. The method for any footage (the story, the passes, the finishing) is `skill-raw-to-final-cut`. Several cameras on a
conversation is `skill-podcast-editing`; a screen recording is `skill-screen-recording-editing`. A brief, a reference or a brand the user gives outranks every default here.

## The plan

Steps 2, 7, 8 and 13 only where the user asked for them. Steps 5, 6 and 10 run on a feed cut unless the user says otherwise, and on a long-form video where the user asked.

1. `transcribe_media` {ref: the recording, format: "phrases"}; over five minutes a job, the same call after it finishes
2. `clean_audio` {ref: the recording, mode: "denoise"} where the user says the room is noisy; `get_jobs` returns the clean item, the same length as the original, so spans read on the original hold on it
3. `manage_timelines` {create: {name, aspect_ratio: the source's shape, or 9:16 for a feed, clips: [{ref, source: [start, end]} per keeper take in order]}}; the response carries the timeline id
4. `transcribe_media` {timeline_id: from step 3} only after step 2, where the cleaned item is read once; takes from the recording read in step 1 carry its words
5. `remove_silence` {timeline_id: from step 3, min_silence_ms: 400, speech_padding_ms: 70, keep: [the payoff pauses, laughs, and the hook or sponsor read as recorded, as [start, end] seconds]}
6. `get_transcript` {timeline_id: from step 3, granularity: "words"} then `remove_words` {timeline_id, matches: ["um", "uh"], cut_aggressiveness: "tight" on a creator cut}
7. `edit_timeline` {timeline_id: from step 3, if_revision, operations: [addTrack {track: {kind: "visual", index: 1, id: "broll"}}, addClip {trackId: "broll", ref, source: [start, end], from: its line's frame} per cover, updateClip {clipId, patch: {volume: 0}} on each; addMarker {marker: {from, label, kind: "chapter"}} at each point; addClip {trackId: "visual-main", clip: {id, type: "text", preset: "end-card", content, from: after the last word, durationInFrames}}]}
8. `auto_zoom` {timeline_id: from step 3, intensity: "light" unless the brief names a stronger one}, or `auto_zoom` {timeline_id, clip_id, moments_seconds: the claim, the reveal, the joke} where a hand-set punch matters
9. `level_audio` {timeline_id: from step 3}
10. `captions` {action: "generate", timeline_id: from step 3, template: "Social" on a feed cut, "Subtitles" on a long one}
11. `check_timeline` {timeline_id: from step 3}: the one check; a sheet only in the four cases below
12. `publish_preview` {timeline_id: from step 3}: publishes its preview, its app_url the link to hand over; `render_timeline` {timeline_id, idempotency_key} for a file used elsewhere
13. `extract_media` {ref: the recording, mode: "frame", at_time: the strongest expression} for the thumbnail, and the cutdowns per `skill-clipping`, where the job asks for them

## What the job needs

- The recording as a library item, or several takes as several items, with words: `transcribe_media`
  with `ref` reads an item (over five minutes, a job); with `timeline_id` it gives the
  clips their words once the takes are on a timeline.
- The destination: 16:9 for a player or a site, 9:16 for a vertical cut; whether it plays with sound
  by default (a feed usually does not).
- The runtime: a creator's weekly video 6 to 12 minutes, a lesson as long as its material, an update
  under 3.
- Footage or screens the user holds that a line refers to; their own material covers a line better
  than anything found.

## Reading the takes

The transcript is read whole first (`get_transcript` sentences, or `transcribe_media` with
`format: "phrases"`, which marks the pauses where a take starts and ends). It gives:

- where each point starts and ends: the chapters;
- every restart, the same sentence begun twice, the second usually the keeper: the take that finishes
  its thought without a stumble, energy over polish where they disagree. An aborted redo is traced
  back to where it began, which is often a sentence or two earlier than the stumble;
- notes to the editor said into the footage ("cut that", "use the second one", "add the chart
  here"): acted on, quoted in the handover, and left as a note at that moment (`edit_timeline`
  addMarker kind note, or `manage_comments` on the timeline at that second) where they ask for
  something not done. Only the instruction is cut, never a line meant for the viewer next to it;
- a finished hook, an intro pick-up or a sponsor read recorded among off-mic talk, which is kept
  whole however loose the talk around it. A sponsor read recorded after the outro moves into the
  first half at a natural break, never into the hook;
- the lines that name something the viewer cannot see (a product, a screen, a place, a number): the
  B-roll list.

Names, products and numbers are where a transcript errs; a doubtful word is checked against the
picture with `inspect_media` frame before a cut rests on it. A recording that is already an edit
(two cameras cut together, captions or a logo laid in) shows it in the `inspect_media` overview:
its own cuts stay, and punches or captions are left off where it carries its own.

## The retention edit

The edit asked for is this section: takes, pauses and fillers, the pace kept up, the framing as it was shot. Punch-ins, B-roll, chapters, an end card, captions, a thumbnail and cutdowns are made when the user asks for them, and offered in one line at the handover otherwise.

Structure first, then the mechanical passes, in the order the tools set.

1. **Takes.** The keeper of each restart goes on as one `edit_timeline` addClip with its span as
   source, each landing after the last; the rest never lands. A take that runs into a good line and
   then a bad one is cut at the last word that lands. The words kept before a restart still connect
   to the words after it; a repeated line's unique lead-in stays; a doubled word can be correct ("in
   in" in "came in in May"), and in a stutter ("that that") the first goes. A join in running speech
   reads better than a partial retake left playing. Every cut sits in the quiet between words
   (`transcribe_media` phrases marks it): a cut on a breath reads as an edit, inside a word as a
   fault.
2. **Words on the cut.** Takes cut from a recording already read carry its words, which every tool
   below reads; `transcribe_media` with `timeline_id` reads only clips without words and answers
   `already: true`, nothing charged, where every clip has them.
3. **Pauses.** A tight dialogue edit leaves about 0.10 s from word to word inside a sentence and
   about 0.12 to 0.18 s between sentences, with a little room tone either side of each join.
   `remove_silence` leaves twice `speech_padding_ms` at each cut, so 50 to 90 gives those joins;
   `min_silence_ms` around 400 decides which pauses are cut at all (the default 700 leaves the
   shorter ones as spoken). A lesson takes longer padding, a creator cut does not. It runs before
   the words are cut, since every cut shifts the word indices. `short_clips` names a word or two
   left between two cut pauses: a piece under about a second between two cuts plays as a stutter,
   so its edges are opened back into the quiet around it (`edit_timeline` trimClip with ripple)
   or the piece goes with `remove_words` where it is filler. `remaining_pauses` lists what is still long; a kept silence
   of about 2 s or more is raised with the user, and a pause where the speaker looks away from the
   camera is cut before the look.
4. **Fillers.** `get_transcript` words, then `remove_words` with `matches` for the fillers this
   person says ("um", "uh", "like" only where it is filler). The pause around a removed word goes
   with it, leaving the beat `cut_aggressiveness` sets: tight about 0.2 s (the closest it goes,
   a little looser than the joins above), balanced about 0.3 s (the default), loose about 0.4 s. `removed` counts the words; `words_touched` appears only
   where a removed word keeps a few frames because its stored timing overlaps a word that stays. Whole false starts go as [start, end] spans. `get_transcript` is
   re-read between calls.
5. **The jump cut.** Every cut on a locked-off camera shows the head jumping. The cut wears its
   jumps, as a talking head edited anywhere does; where the user wants them hidden, `auto_zoom`
   with no `clip_id` holds alternate short segments closer for their whole length (`held_closer`
   names them), B-roll covers the join, or a chapter card sits between the points.
6. **Sound across a cut.** Where the picture changes but the voice should carry (B-roll coming in
   mid-sentence, a cut to another take, a line that should be heard before its face appears), the
   sound and the picture cut at different moments: the voice starts a beat before its picture (a
   J-cut) or runs on over the next picture (an L-cut). `edit_timeline` detachAudio {clipId} on the
   clips either side of the cut gives each sound a clip of its own (`get_timeline` lists them),
   which still moves with its picture until unlinkClips {clipId} on each sound. trimClip then moves
   the sound's cut alone, by the same frames on both sides: for a J-cut the earlier sound's end and
   the later sound's start move back, for an L-cut both move forward, about 10 to 30 frames from
   the recording's own handles, so one voice hands to the next with no overlap.

What stays: the pause before a payoff, the laugh after a line, the breath that shows thinking. A cut
that removes every gap reads as a machine talking.

## A target length and a cold open

Where the user names a length, the cut comes from asides first, then a second example of the same
point, recaps, long build-ups, and pauses last. A stated maximum is a maximum ("under ten minutes"
means under). A cut can orphan a reference ("as I said", "like the one before"), which is read for
in `get_transcript` after it; where reaching the length means losing something real, the handover
says what it lost.

A cold open is made where the user asks for one, and offered in one line where the opening is slow:
a moment from later, about 5 to
15 seconds, that works with no setup and ends on a button (a punchline, a reveal, a line that lands),
copied to the start while the original stays in place. It is a variation (`manage_timelines`
create with `parent`), so the straight opening is still there to compare, and the handover names
the runner-up moment.

## Pace, from what editors use

No study gives one right interval; these are working ranges from creator editors, to set against the user's own style:

- **Cuts**: a creator's video runs a cut every 3 to 8 seconds; a calm lesson or founder update holds 15 to 25 seconds between cuts, broken by short bursts.
- **Punch-ins**: about 110% across a jump cut, about 120% on a line with weight, each framing held a few seconds, and not more often than once every three or four cuts.
- **Too much backfires**: constant zooms and cuts tire viewers, older audiences most.
- **B-roll** goes over an explanation longer than a couple of sentences, laid with the voice running under it (an L-cut) so the sentence is not broken.
- **The user's retention graph** (in their YouTube analytics) shows where viewers left; those dips are where the next edit tightens.

## Punch-ins

Punch-ins are a look, made where the user asks for zooms or a reference shows them. `auto_zoom`
reads the words the clip carries and punches on sentence starts and pauses, cycling a few framings,
at the rhythm of `intensity`: light (about one punch per eight seconds at 112%) unless the brief
names a stronger one, medium a creator's video, strong a fast feed cut. It writes the scale and position keyframes
and replaces what they held, so it runs once the cut is final, and again after any later cut.

Hand-set punches beat the rhythm where a line matters: `moments_seconds` with `clip_id` puts the
punch on the claim, the reveal and the joke and nowhere else, which reads as intent. A punch lands on
the first word of the line. The face stays whole: a punch that crops the forehead or the chin is too
close for the framing the user shot, and the eyes sit about a third down the frame. Where the clip's
subject has been read (`auto_reframe`), each punch holds on the face; a talking head framed off
center is reframed before it is punched.

None lands in the first few seconds or right as the face returns from B-roll, and a zoom out is not
followed straight by a zoom in. `auto_zoom` sets its own scale (about 112% at light); a punch at a
chosen size, such as 120% on a line with weight, is `edit_timeline` setKeyframes scale on the clip,
which replaces that clip's whole scale track, `auto_zoom`'s punches included.
A slow push, about 1.0 to 1.08 over 4 to 7 seconds, is rare and kept for a line that carries the
video (setKeyframes scale, or cameraMove slow-push).

## B-roll

Covers are `skill-b-roll`: where one earns its place, finding it (the user's own footage and
screens first, then the real thing from the world, then stock), placing it and its sound. For a
talking head:

- The real interface is the file itself, never a model's redraw (`skill-screen-recording-editing`).
- One cover per point at most in a lesson; a creator's video covers more and shorter.

## Chapters and the end card

Chapters go where the points change, not where the takes did: `edit_timeline` addMarker kind chapter
at each point's first word, three or more, the first at frame 0, each at least ten seconds
(`skill-timeline-operations`). `get_timeline` returns them, which is what a platform's timestamp
list is written from; their frames are set after the last cut, read off `get_transcript` sentences.
A chapter card on the picture is a text clip (preset "title", or its own `fontSize` at 4% of the frame's height or more) over the first second of
the point, or a graphic from the Titles shelf (`skill-motion-graphics`).

The end card holds 8 to 20 seconds after the last line: what to watch next, the ask, the mark. A text
clip with preset "end-card" is the plain version; a card from the Calls to action shelf placed with
`compose_motion` the designed one. The video ends on the card, never on the person reaching for the
camera; the last take is trimmed to the last word that lands.

## Sound

`clean_audio` denoise on the recording where the user says the room is noisy (cloud processing), before any cut, since the cleaned item
takes the clip's slot whole (with `timeline_id` and `clip_id` the clip's words stay). Once the cut is
final, `level_audio` brings the speech to the delivery target and evens the takes, which makes a
video cut from several recordings sound like one sitting. A bed and the duck under the voice are
`skill-sound-design`; a talking head usually carries no bed.

## Captions, thumbnail, cutdowns, the series

- Captions: `captions` generate
  (`skill-animated-captions`); Subtitles or Broadcast for a long video in a player, Social for a feed cut.
- The thumbnail is one of the recording's own frames (`inspect_media` overview, `extract_media`
  frame at the strongest expression), built in `skill-making-thumbnails`.
- The vertical cutdowns are the moments that stand alone, cut as a set with `cut_clips`
  (`skill-clipping`); a vertical version of the whole video is `skill-content-repurposing`.
- A channel repeats its shape, so the parts are built once: an intro or outro is its own timeline
  nested in each episode as one clip (`edit_timeline` addClip with `timeline_id`); a lower third or
  end card is kept with `compose_motion` `save_as` and placed by name; a caption look with
  `save_template_as`; a whole episode's shape as a template (`manage_timelines` template), the next
  one made with `from_template` and `fill`, the new takes in its holes.

## The check

- One `check_timeline`: `ok` true is the pass, and each warning in `issues` is still read. It does
  not read text burned into the footage, or whether a take is the right one. A span placed with
  addClip `source` already lands in the quiet between words; a later trim or split by frames can
  land inside one, which the check names ("A clip starts inside the word ..."), and that edge moves
  the few frames into the quiet before or after the word (`edit_timeline` trimClip with ripple),
  so the word plays whole or not at all.
- `get_transcript` {timeline_id, granularity: "sentences"} once more after the last cut, read join
  by join with the words either side of each cut together: a word said twice across a join ("the
  the"), a sentence that now stops half way or starts mid-thought, a restart that survived, a few
  words left alone between two cuts. Each is fixed where it stands: the extra word with
  `remove_words`, a half sentence by opening the edge back to where the thought ends (trimClip) or
  taking it out whole as a [start, end] span. Then: every point whole, no false start survived, no qualifier left with a cut; the
  first lines open on the point, not on a greeting the cut could have removed; whatever the opening
  promises is still delivered by what is left; nothing after the last word. `get_timeline`: any chapters three or more, each long enough, an end card its full time.
- Frames in four cases: a finding names a clip, the look alone is the judgement, the user asked
  for the work to be verified, or nobody sees it before it is used. One picture covers it:
  `inspect_timeline` with `sheet: true`.

A last pass over the whole video is in `skill-finish`.

## Handover

- A talking head for a feed: 9:16 unless a channel is named, opening on the point rather than a greeting, pauses and fillers out and captions on unless the user says otherwise.
- A long-form video: the source's shape, three or more chapters where it has them, nothing after the last word but the end card.
- Speech at delivery level (`level_audio`); in the app from its first media, where it plays, the result's app_url the link the user opens; `render_timeline` makes a file for use elsewhere.
- With it: the check's result and whether frames were drawn; any notes to the editor heard in the footage, quoted; silences of about 2 s or more left in; what a length cut lost; a cold open's runner-up.
- Also possible, offered in one line rather than made: punch-ins, captions, B-roll, chapters, an end card, a thumbnail, vertical cutdowns, a cleaned room sound.
