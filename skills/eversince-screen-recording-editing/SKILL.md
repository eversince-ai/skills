---
name: eversince-screen-recording-editing
description: "A screen recording into a demo someone can follow: dead time cut, zooms on the actions, each step named, the interface kept true."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-screen-recording-editing"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

A screen recording holds the work and the waiting in equal measure, and the viewer came for the work. The demo is the same session at the speed of understanding: every wait, wander and false start gone, a zoom where the action is too small to follow, each step named by a voice or a label, every result held long enough to land. The interface itself is the claim, so its pixels stay as recorded: framed, cut, zoomed and pointed at, never restyled. A narrated film about a product is `skill-launch-videos`; a video that explains an idea is `skill-explainer-videos`. A brief, a reference or a style from the user outranks every default here.

## The plan

1. Read the recording into beats: each action, when it starts, when its result is on screen
2. Cut the dead time and speed the waits that matter
3. Zoom on the actions that are too small to follow, starting and returning wide
4. Name each step: the voice, captions, or a short label
5. Frame it (a background and rounded corners, where wanted) and make the vertical version if asked
6. Check readability and private data, then hand over

## What the job needs

- The recording as a library item. A zoom enlarges what was recorded, and text softens first: 2x on a 1080p capture is effectively 540p, so past about 1.5x it wants a 4K or Retina capture.
- One workflow, end to end. Five features in a row is a tour, and a tour reads as a slideshow.
- Where it plays and how long: a homepage demo 60 to 90 seconds, a paid social cut 15 to 30, a help article 2 to 4 minutes with each step under about 40 seconds, a sales follow-up 3 to 5 minutes. A raw ten-minute session usually holds about a minute of demo.
- Voice or none. A narrated demo is paced by the voice, a silent one by the actions.

## Reading the recording

You have the pixels, not the cursor's clicks, so find the actions from what changes on screen: a field filling, a menu opening, a page changing, a modal appearing. Start with `inspect_media` `overview` for the session's shape and `window` to grid the stretches that matter. Where someone narrates, `transcribe_media` with `ref` gives the words the cut follows. `inspect_media` with a `prompt` uses credits and can wait in a queue, so ask one only for what the frames and the transcript cannot answer, kept narrow (when each action starts and its result shows, when the screen waits, loads or idles); it returns the seconds.

Write the beats down before cutting: the action, the frame it starts, the frame its result is on screen, and the area of the screen where it happens. A beat whose result cannot be named is not a beat yet.

## Cutting dead time

`remove_silence` cuts pauses in speech and knows nothing about a spinner. Dead time on a screen is visual: a page loading, a progress bar, the mouse wandering, a menu opened and abandoned, a typo typed and deleted. Cut it with `edit_timeline` rippleDeleteRange, which closes the gap on every track so the voice and picture stay together, working from the last span to the first since each cut moves every frame after it.

- **A wait that is part of the claim stays, faster.** Split it and speed it (`setSpeed`) so it lasts about two to five seconds on screen whatever its real length (one and a half to three in a fast product demo): a long render plays much faster than a short install. A wait where nothing changes on screen is cut instead. The sped stretch is muted (updateClip volume 0), since fast keys and fan noise only distract. Speed is one constant per clip, so where someone speaks during the wait, split around the words: they play at normal speed and only the stretches either side are sped. The result itself arrives at normal speed. Mark the sped stretch (a small "8x" label) so it does not suggest a speed the product does not have.
- **The rest can play a little faster.** Cutting the dead parts and playing the rest at 1.25 to 1.5x is common; a narrated stretch tops out around 2x, and needing more means there is still dead time to cut. The voice keeps its pitch at any speed.
- **Typing with no story in it goes faster or goes.** The one line that causes the result (a command, a prompt, a search) is typed on screen at a speed that can be read.
- **Late in, early out.** Each beat starts as the action begins and ends once its result is readable. Leave about a quarter to half a second after a click before cutting, and hold a result at least a second and a half, longer when it has to be read. A fast product demo or ad cut runs tighter: about 0.1 to 0.2 seconds of pause at each cut, a payoff held half a second to a second as it lands, and logins, cursor hunting and tab switching cut out.

## Zooms

Zooming on the action is the look viewers now expect from screen demos, and done badly it is the most common complaint about them. The craft:

- **Start wide** so the viewer gets their bearings, and **return wide** between steps that move around the screen.
- **Zoom on what is too small to follow:** a click on a small control, typing in a field, a value that changes, a line of text that has to be read. Stay wide on a dashboard where every panel matters, on a spreadsheet or timeline that spans the screen, and on anything already full-frame.
- **What the frame holds:** the whole pane or panel where the action is, with its title, labels and controls, not one detail inside it. The desktop, dock, browser tabs, address bar and notifications stay out unless they are what is being shown. Push in on one part of the pane only while the voice or the action singles it out.
- **How far:** until the text the viewer needs reads at about 2.5% of the video's height (about 27 px at 1080p); tighter only loses what surrounds it and softens the picture. On a full desktop capture that is usually about 1.5x, up to 2x for small text, no further than the capture's resolution allows.
- **How:** a glide in with `setKeyframes` on `scale` and `position` with "smooth" easing, about a second (0.8 to 1.2), aimed at the element, not the screen's center. The zoom out takes the same time and easing; a quick snap back reads as a jolt. A cut-in to the region (`splitClip` at the beat's edges, then `auto_reframe` with `view` {x, y, width}) is the alternative where a glide would cross too much. `auto_zoom` is for talking footage and lands beside the action on a screen, so do not use it here.
- **Aiming the glide:** for a full-frame clip, to put the point at (px, py) (fractions of the frame, read off an `inspect_media` frame with `grid: true`) in the center at scale s, set position x = (0.5 - px) × s and y = (0.5 - py) × s. Keep each within ±(s - 1) / 2, or the frame's edge shows; near an edge, the point lands off center instead. Draw one frame of the first zoom (`inspect_timeline` at its hold) to confirm it landed, then reuse the numbers.
- **When:** the move follows the words, not the pointer: it starts as the thing is mentioned, and in a silent demo as the action begins. Pointer movement alone moves nothing. A cut in the recording is no reason to reframe; a jump cut on the screen needs no new framing to hide it.
- **How long:** hold each framing at least a couple of seconds. Where the actions come faster than that, stay on one frame wide enough to hold them all instead of moving back and forth. End the zoom when the action ends, and at the end of a sentence where there is a voice.
- **No small reframes.** A new frame that shows mostly the same thing, a little larger, smaller or shifted, reads as a twitch. Keep the frame you have until the subject changes or the viewer needs something the current frame does not show.
- **How often:** the recording plays whole unless a moment needs a zoom; a minute of demo usually needs two to four, and a dense stretch at most one every three to four seconds. Merge quick clicks in one area into one zoom, and pan from one zoom to the next nearby one instead of going out and back in.
- **Once zoomed, hold still.** A slow drift across a beat pulls the eye off the interface. Text read down a page is the exception: one push in for the passage, then a gentle move down at the same size, not a new zoom per line.

## The interface stays true

- **Not graded.** Interface and brand colors are what is being shown; only a screen filmed with a camera is corrected for the cast the camera added.
- **Not re-rendered.** A screen passed through a video model comes back as a picture of an interface. The recording is the file.
- **Not invented.** Never add a result the product did not produce or suggest a capability it does not have. Where something has no real screen, a drawn stand-in that moves the way the feature behaves (a graphic, never a pretend product page) or a terminal for a command.
- **Private data does not ship.** Read every beat's frames for names, emails, customer records, keys and tokens, and cover what shows with a pixelate or blur effect confined to a rect mask (updateClip effects with maskId), for as long as it is visible. A mask does not move, so where the window scrolls, split the clip and cover each piece.

## Words, cursor and sound

- **A narrated demo** carries its words in the voice, at about 130 to 150 words a minute with a short pause after each major action. The voice can lead a new screen or zoom by a fraction of a second, so the viewer hears what is coming as it appears. Captions sit clear of terminals, status bars and the controls in use, in every shape. Captions for a feed or where asked (`skill-animated-captions`): Lit box reads over a light or busy interface; over a dark one, Social, or Lit box with a light `backgroundColor` and dark `color`.
- **A silent demo** names each step with a label: a text clip over the beat, six words or fewer, sentence case, one position and one look throughout, on screen two to three seconds. The default white text fails over a light interface: over a light screen, the label takes dark `color` or a box (`backgroundColor` and `backgroundOpacity` on the text clip).
- **Click marks and callouts** where the user wants them: a ring on the click point, a short line naming what happened, a key-shortcut pill when a shortcut is pressed, or a soft spotlight or highlight box on a small control (`skill-motion-graphics`), placed from a frame with its grid, never by eye. One callout per beat at most.
- **Music,** where asked, low and even with no vocal: `duck_music` with `ref` (`skill-sound-design`).

## Framing

The look of current demo tools: the recording scaled down a little (`transform` scale about 0.88 to 0.94) with rounded corners (`transform` radius about 8 to 12 at 1080) over a quiet, mid-tone or desaturated background (a solid clip on a track below). A bright or busy background competes with the interface. A face camera, where there is one, keeps one corner and one size throughout, about a fifth of the frame's width, and the screen is framed around it so it never covers what is being used or talked about. Moving it is the last resort, for a stretch where no framing keeps the action clear, and it goes back afterwards.

Switching between the camera full screen and the screen makes the viewer find their place again, so it happens sparingly and each side holds for a stretch. The video can open and close on the camera; while the speaker is still on what the screen shows, the screen stays up. A few frames of camera between two stretches of screen reads as a glitch: keep the screen on through it.

## The vertical version

A desktop squeezed whole into 9:16 is unreadable. Open on the result with a short line of text at the top, zoom harder than in 16:9, and crop to the area of the action for most beats; the whole screen plays as a band (updateClip objectFit "contain") only where the viewer needs the map. A face, where there is one, stacked with the screen holds attention. Keep text and the action out of the bottom fifth and the right edge, under the platform's buttons. Build it as its own timeline (`skill-content-repurposing`), since the zoom plan of one shape does not serve the other.

## The check

One `check_timeline` reads the cut: `ok` true is the pass, and each warning in `issues` is still read. It does not read the interface's own text, so readability and private data are judged on the picture. `inspect_timeline` with `sheet: true` gives the whole video; `sheet` and `tiles` space frames evenly and cannot be aimed at beats, so look at specific moments with `inspect_timeline` `seconds`, and at single frames where a finding names a clip.

- **Readable where it matters:** the words a beat depends on read at the size it is watched, about 2.5% of the video's height or more.
- **Bearings:** it starts wide and returns wide between moves; no zoom on a stray click, no small reframe, no framing held under a couple of seconds.
- **Nothing dead:** no stretch where the screen waits or wanders without a reason.
- **Cause and effect:** every result follows the action that caused it, on screen.
- **True:** colors as recorded, nothing invented, every sped-up wait marked.
- **Private:** no name, address, record or key visible anywhere.

A last pass over the whole video is `skill-finish`.

## Handover

- The demo with its dead time out, zooms on the actions that need them, each step named, nothing private on any frame, colors as recorded, the voice at delivery level. In the app from its first media; the result's app_url is the link, and `render_timeline` makes the file.
- You can also make: a vertical cut, a GIF of one step (`render_timeline` format gif), a framed version with a background, click marks and callouts, a voiceover, a thumbnail, music.

## An example plan: a demo from one screen recording

1. inspect_media {ref, mode: "overview"}, then {ref, mode: "window", window: {start, end}} over the stretches that matter; {ref, prompt: when each action starts, when its result shows} only for what the frames and transcript leave open
2. manage_timelines {create: {name, aspect_ratio, clips: [{ref}]}}
3. transcribe_media {ref} where there is narration
4. edit_timeline {timeline_id, if_revision, operations: [rippleDeleteRange per dead stretch, last first; splitClip and setSpeed per wait that stays]}
5. The zooms: edit_timeline {timeline_id, if_revision, operations: [setKeyframes on scale and position per zoomed beat: wide, in over about a second, hold at least a couple of seconds, out over the same]}
6. Words: captions {action: "generate", timeline_id, template: "Lit box"} for a narrated feed cut, or edit_timeline addClip {trackId, clip: {id, type: "text", content: the step, from_seconds: the beat's start, duration_seconds: its length}} per beat, dark text or a box over a light screen
7. duck_music {timeline_id, ref} only where asked; level_audio {timeline_id}
8. check_timeline {timeline_id}; inspect_timeline {timeline_id, sheet: true}, then {timeline_id, seconds: the beats to read}
9. publish_preview {timeline_id} → the link; render_timeline {timeline_id, idempotency_key} for a file
