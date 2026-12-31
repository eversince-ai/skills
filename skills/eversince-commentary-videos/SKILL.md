---
name: eversince-commentary-videos
description: "A reaction or commentary over someone else's video: the creator in front, the source under them, one layout, dead watching cut."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-commentary-videos"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

In a commentary or reaction video the viewer comes for the creator, not the clip. The source is the occasion: it sets up each beat, and the creator's voice, face and point are what the video is. Every choice in the edit (the mix, the layout, what is trimmed) keeps the creator in front and the source just clear enough to follow. This skill edits a reaction, a breakdown or a commentary over someone else's video, from the recordings to the finished cut. A conversation between people in the room is `skill-podcast-editing`; clips lifted from a long recording are `skill-clipping`. A brief, reference or style from the user outranks every default here.

## The plan

1. Line up the creator's camera, their microphone and the source on one timeline
2. Read what was said and what the source shows, and decide the layout
3. Trim: dead watching time and the creator's false starts out, real reactions kept
4. The layout, with full screen on the creator for the long breaks
5. Balance the two sounds: the creator in front, the source under them
6. Receipts, labels, punch-ins and captions where they help
7. Check, then hand over

## What you need

- **The recordings, and how they were made.** Most reactions arrive one of three ways:
  - **A camera, a microphone and the source as separate items** (the source downloaded, or a screen capture of the player): `sync_recordings` with all of them lines them up by sound, each on its own track. This is the setup that allows everything below.
  - **One screen recording with the webcam already composited** (a streaming tool's output): the layout and the balance are baked in. The edit is cuts, trims and what goes on top.
  - **The source heard in the creator's microphone** (played on speakers, not headphones): it arrives twice, slightly out of step, and the bleed cannot be removed; only the separate source can be turned down.
  - **The source's sound mixed into the creator's microphone track:** the two cannot be balanced apart afterwards. `clean_audio` keeps voices, both of them, so a source too loud or too quiet in that track stays as it was recorded; a separate recording of each is what can be balanced.
- **The source as its own item where the user has it.** A clean copy of the original has no browser tabs, no scrub bar, no paused play button and better picture than a screen capture. Synced by sound to the creator's recording, it replaces the capture's picture.
- **Whose clip it is** (below, Rights).

## Reading the material

- `transcribe_media` with `timeline_id` gives words to the creator and the source alike. The creator's words tell you where they talk, pause the clip, restart a sentence or go quiet. The source's words tell you which lines a cut keeps for the viewer to follow.
- `inspect_media` mode `window` over the source shows where its subtitles, faces and on-screen text sit, which decides where the creator can go.
- A long breakdown with several sources: `inspect_media` with `cuts` on each source shows where its shots change, useful for cutting inside it cleanly.

## Trimming

The edit is mostly removal.

- **Dead watching time goes.** Stretches where the source plays and the creator neither speaks nor visibly reacts, unless that passage is the setup for the next reaction or point. A viewer waiting through the source with nobody commenting leaves for the original.
- **Real reactions stay.** A shocked silence, a double take, a laugh, a face that changes: a few seconds of the creator not talking is often the best moment in the video. Read the creator's face over a quiet stretch (`inspect_timeline` with `span`) before cutting it as dead air.
- **The creator's housekeeping goes:** false starts, repeated takes, "wait, let me go back", hunting along the scrub bar, pausing and resuming.
- **The source keeps its sense.** A cut inside the source does not leave the viewer unsure what the creator is reacting to: keep the line or the moment the reaction answers, and cut the source on its own pauses or shot changes.
- **Every track together.** `edit_timeline` rippleDeleteRange with no `trackIds` cuts the creator, the microphone and the source in one place, so every reaction stays on the beat that caused it.

## The layout

One layout for the whole video, chosen once. A layout that changes from beat to beat makes the viewer find the creator again each time.

- **Picture in picture** for a 16:9 source: the creator in a corner, the source behind (`apply_layout` with a `pip-` layout, the source in `main`, the creator in `inset`). The corner is the one clear of the source's subtitles, faces and action: subtitles at the bottom put the creator at the top. Head and shoulders, tightly framed, read at inset size; `auto_reframe` on the creator's clip keeps the face in its slot.
- **Side by side** when the source is vertical or square, or when the creator and the source belong on equal footing: `split-h` on a 16:9 timeline, `split-v` stacked on a 9:16 one.
- **Crop the player.** Browser tabs, the address bar, the player's scrub bar and controls, desktop margins: `auto_reframe` with `view` on the source's clip shows only the player's picture. A clean copy of the source needs none of this.
- **Full screen for the long breaks.** When the creator pauses the source and talks for about four seconds or more, cut to the creator full frame: split both clips at the pause (`edit_timeline` splitClip), take the creator's piece out of the layout (updateClip {frame: null}) and remove the source's frozen piece. Cut back to the layout the moment playback resumes. Keep the paused frame up only when the creator is pointing at something in it. A pause under about four seconds stays in the layout.
- **Straight cuts.** Switches between the layout and full screen are straight cuts. A short dip or a divider belongs only between separate sources in a breakdown of several.

## The two sounds

The creator's voice is the one the viewer follows. Two voices at the same level at the same time is the commonest way a reaction becomes unwatchable.

- **The creator leads, the source sits under.** While the creator listens, the source plays about 2 to 4 dB under the creator's speaking level, loud enough to follow and not louder than the creator. `level_audio` brings everything to the platform's target, then `level_audio` with the source's `clip_ids` and a `target_lufs` about 3 under (-17 against YouTube's -14) sets the source under it.
- **The source dips under the creator's speech.** Whenever the creator talks over a playing source, the source drops well under them, about a quarter of its level or lower, and comes back as soon as they stop, so the viewer hears what happens next. `duck_music` dips music clips only, so the source's dips are volume keyframes on its clip (`edit_timeline` setKeyframes on `volume`), placed from the creator's word timings: down over about a fifth of a second just before the first word, back over about a third of a second after the last, and held down through pauses under about two seconds so it does not pump.
- **Clean the creator only.** `clean_audio` on the creator's microphone where the room is noisy. The source keeps its own sound unless it is badly damaged.
- **Music**, if any, sits under both (`duck_music`); most reactions need none.

## On top

- **Receipts as the real thing.** When the creator backs a point (a post, an article, a chart, a comment), show a readable screenshot or capture of the real page, brought in with `import_media`, rather than the words typed into a box. A real page is proof; a typed quote is a claim. Large enough to read on a phone, held long enough to read.
- **A label when a new source starts** in a breakdown of several: its title and where it is from, small, a few seconds.
- **Punch-ins** on the big reactions and on full-screen commentary across jump cuts (`auto_zoom` on the creator's clip, or a scale by hand). Sparing: a punch on every reaction is noise.
- **Captions,** if wanted, kept clear of the source's own burned-in subtitles: `skill-animated-captions`.
- **Color:** the source keeps its own look; grading it makes it look less like what the creator is reacting to. The creator's camera can be graded and matched across cameras: `skill-color-grading`.
- **A cold open,** if the user wants one: the strongest reaction, a few seconds, before the source is introduced.

## Rights

Reacting to someone else's video does not make it the user's. Instagram holds back reposted content from recommendations and prefers the original. YouTube's reused-content policy treats someone else's video with light edits as ineligible to earn, permission or not, and a channel found doing it can lose earnings on every video, not only the one; commentary that adds the creator's own point, critique or explanation throughout is what makes the video theirs. So the creator is doing something for most of the runtime, not watching: the same edit as trimming dead watching time. The layout kept on screen throughout also shows at a glance that this is a reaction, not a re-upload. Content ID still claims a source automatically, commentary or not, and long unbroken stretches of it draw claims more readily: keep each stretch of the source as short as the point needs. Credit the source on screen or in the description.

## The check

- One `check_timeline`: `ok` true is the pass, and each warning in `issues` is still read. It does not read the source's burned-in subtitles.
- `inspect_timeline` with `sheet: true`: the creator does not cover the source's faces, subtitles or the action, no browser or player chrome shows, and full-screen breaks cut back cleanly.
- `inspect_timeline` with `span` across a few cuts: every reaction lands on the moment that caused it, and the source dips under the creator's speech and comes back after.
- `get_transcript` around the cuts: no sentence of the creator joined into something they did not say, and the source keeps the line each reaction answers.

A last pass over the whole video is `skill-finish`.

## An example plan: a reaction to one video

1. manage_timelines {create: {name, aspect_ratio: "16:9"}}
2. sync_recordings {timeline_id, refs: [the creator's camera, their microphone, the source or its screen capture]}
3. transcribe_media {timeline_id}; inspect_media {ref: the source, mode: "window", window: {start, end}} for where its subtitles and faces sit
4. edit_timeline {timeline_id, operations: [rippleDeleteRange over each stretch of dead watching and each false start]}
5. auto_reframe {timeline_id, clip_id: the source, view: the player's picture}, if it is a screen capture
6. apply_layout {timeline_id, layout: "pip-top-right", slots: [{slot: "main", clip_id: the source}, {slot: "inset", clip_id: the creator}]}
7. edit_timeline {timeline_id, operations: [splitClip at each long pause, updateClip {frame: null} on the creator's piece, removeClip the source's frozen piece]}
8. level_audio {timeline_id, platform: "youtube"}, then level_audio {timeline_id, clip_ids: the source's clips, target_lufs: -17}
9. edit_timeline {timeline_id, operations: [setKeyframes {clipId: each source clip, property: "volume", keyframes: dips under the creator's words}]}
10. check_timeline {timeline_id}, then publish_preview {timeline_id} → the link; render_timeline {timeline_id, idempotency_key}
