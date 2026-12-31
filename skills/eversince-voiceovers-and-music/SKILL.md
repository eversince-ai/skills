---
name: eversince-voiceovers-and-music
description: "A script read in a chosen voice and a track made to the length and mood of the video, every take kept. The mix itself is sound design."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-voiceovers-and-music"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

This skill makes a voiceover from a script and gets the video its music. Every take is kept beside the timeline so the user can choose. The mix, effects and cleaning a recording are `skill-sound-design`. What the user asks for outranks every default here.

## Where generation runs

Generate images, video and sound outside Eversince with any model. Fal and Replicate are recommended. Each uses one API key. For a library input, use the item's `url` from `get_items` if the provider can reach it.

Use `manage_destination_links` with `action: "link"` for one destination. Choose a project or a folder in it, an existing manual collection or a timeline's media. Omit the destination for the library. Reuse the callback address (Fal `fal_webhook`, Replicate `webhook`). Results arrive even after the session ends. Use `action: "get"` with `link` and `request_ids` to check them in order. Other files can come in through `import_media`.

Use `update_items` to keep the model, prompt, settings and sources. A collection following Generations includes items with a prompt automatically. To reuse a shot, add its ref to a collection like B-roll.

## The plan

1. Pick a voice
2. Write the script for the ear and direct it with tags
3. Generate two or three takes; fix a bad sentence on its own
4. Music: the user's track imported, or one generated
5. Keep every take beside the timeline, place the chosen ones, put the music under the voice

## The voice

A voice model's own library lists its voices with gender, age, accent and style, each with a sample to hear. Pick for the video and its audience (age, energy, accent), and keep the same voice and settings across a series.

## The script and the tags

A voice model reads the text exactly as written, so the script is where you direct the read. The tags below are ElevenLabs' (v3 and later); another model's guide gives its own.

- **Spell it as said:** numbers, dates, prices, abbreviations and symbols written out ("two thousand twenty-six", "forty percent", "Doctor"). A name it mispronounces can be written in IPA between slashes ("/ˌbaɪoʊˈkemɪstri/"), or respelled.
- **Rhythm:** commas and full stops set the pace, an ellipsis adds a pause and weight, a word in capitals takes the emphasis.
- **Tags** direct the delivery and are not spoken: lowercase in brackets, before the words they change. Emotion ([excited], [sad], [curious]), reactions ([laughs], [sighs], [gasps]), delivery ([whispers], [shouts], [sarcastic]), or a description ("[warm, unhurried]"). Use one or two at a time. A tag only works within what the voice can do, so a soft voice will not shout well; pick the voice for the delivery you need. Short pauses can be cued ([short pause], [long pause]), one cue per clause; a pile of tags or cues makes the pace drift and adds artifacts, so a long or exact pause goes in on the timeline.
- **The register:** conversational (to one person, relaxed), direct (confident, second person), minimal (few words, real pauses), raw (imperfect on purpose), hype (short phrases, each harder). Avoid the announcer read.
- **Length:** about 130 to 160 words a minute for narration, slower for dense material. Very short inputs come out less stable, so generate a paragraph rather than single lines where you can.

## Takes

- Stability (0.5 by default on ElevenLabs): higher holds one delivery across takes, for narration and a series; lower is more expressive and varies more. Similarity is how closely it tracks the voice, and a seed gives a close repeat. A read that comes out over-dramatic takes plainer tags and a little more stability; a stiff one, a little less.
- Make two or three takes and pick on emphasis, pronunciation and clean sound. Fix a stumble or a wrong stress in the script or the tags and regenerate only that sentence.

## Music

Unless the user has something else in mind, music is one of two things:

- **The user's track,** brought in with `import_media` (or already in the library, `search_library` type audio). The user is responsible for its rights.
- **Generated** with a music model, offered beside the user's own track. Some models take an exact length, a timed arrangement, a key and tempo, or lyrics; the model's guide says which. A track that sets its own length is trimmed on the timeline.

**The prompt reads like session notes:** genre, tempo, key, two precise mood words (yearning, defiant, not happy or sad), the instruments, the structure, and what to leave out ("no slow intro, no fade out"). Instrumental is the default; vocals when the lyrics are the point.

**Under a voice,** ask for no lead melody in the vocal range and no crescendo of its own, so the voice stays clear. For a short video ask for full energy from the start; a track still building when the video ends never arrives. Two to four versions, changing one thing at a time, give the user a choice.

## Keeping and placing

A destination link for the timeline (`manage_destination_links` link with `timeline_id`) lands every take in its media, so the user can hear and swap them in the app; rename where the names do not tell them apart (`update_items`). Place the chosen voice on its own track (`edit_timeline` addTrack kind "audio", addClip by ref). `duck_music` with `ref` lays the chosen track under the cut and dips it under every word, then `level_audio` for the platform. To land cuts on the music's beats, see `skill-sound-design`.

## Handover

- The voice and the music placed, the music under the voice, every other take beside the timeline.
- You can also make: takes in another voice or language, the track at another length, a version with vocals, sound effects (`skill-sound-design`).

## An example plan

1. manage_destination_links {action: "link", timeline_id} → the address
2. Two or three voiceover takes on a voice model, the script with its tags, the address as each request's callback
3. import_media the user's track, or two to four music versions on a music model with the same callback
4. manage_destination_links {action: "get", link, request_ids} → every take, in the timeline's media
5. edit_timeline {timeline_id, operations: [addTrack {track: {kind: "audio", id: "voice"}}, addClip {trackId: "voice", ref: the chosen take}]}
6. duck_music {timeline_id, ref: the chosen track}; level_audio {timeline_id, platform}
7. check_timeline {timeline_id}; publish_preview {timeline_id} → the link
