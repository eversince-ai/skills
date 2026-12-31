---
name: eversince-consistent-characters
description: "An AI person or character made once, face and voice, and kept identical in every scene: the reference set, generating from it, posting it."
metadata:
  publisher: eversince
---

This is Eversince's own skill. When Eversince is connected, `manage_skills` with `action: "get", id: "skill-consistent-characters"` returns its current version; read that one, since this copy can be older. A skill named here as `skill-<name>` is installed beside this one as `eversince-<name>`, and a part of this skill sits in its folder as `<id>.md`.

A consistent character is a person or designed figure who looks the same in every generation. References hold identity; descriptions do not. A character who exists only as words in prompts becomes a different person each time. The work is building the reference set and generating from it. Shot design is `skill-ai-filmmaking`; a drawn or rendered world is `skill-ai-animation`. Build a character on a real person's likeness only from photos that person supplied for it; otherwise invent the character. A brief, reference or brand from the user outranks every default here.

## Where generation runs

Generate images, video and sound outside Eversince with any model. Fal and Replicate are recommended. Each uses one API key. For a library input, use the item's `url` from `get_items` if the provider can reach it.

Use `manage_destination_links` with `action: "link"` for one destination. Choose a project or a folder in it, an existing manual collection or a timeline's media. Omit the destination for the library. Reuse the callback address (Fal `fal_webhook`, Replicate `webhook`). Results arrive even after the session ends. Use `action: "get"` with `link` and `request_ids` to check them in order. Other files can come in through `import_media`.

Use `update_items` to keep the model, prompt, settings and sources. A collection following Generations includes items with a prompt automatically. To reuse a shot, add its ref to a collection like B-roll.

## The plan

1. Reuse approved images and character sheets. Make only what's missing. Choose one image model that edits from a source and accepts several references. Check its guide for character consistency.
2. Get the callback with `manage_destination_links` and `action: "link"`. Use `project` or an existing manual `collection` when it fits the whole batch. Omit the destination for the library.
3. For a new canonical image, use text-to-image with the character description, realism markers and camera language.
4. For a new sheet, use the canonical image (`url` from `get_items`). Show the angles, expressions and distances the job needs in one grid in the same style.
5. inspect_media {refs: [the canonical, the sheet]} → the sheet checked against the canonical
6. Each scene: the canonical and the sheet as references, with the scene, the character named and the action as the prompt
7. Each shot: image-to-video from a scene of step 6, the canonical as a reference where the video model takes one
8. With `update_items`, record each result's `name`, `made_with`, `prompt` and `made_from`. Include the actual inputs, such as the canonical image and sheet for a scene, then that scene for a shot.

A speaking scene, on a video model that takes a voice reference for a character:
9. search_library {query: "voice <name>"} → the voice recording already kept for the character; then step 12
10. otherwise the voice recording: three or four natural sentences from a voice model in the character's voice, brought in → an audio item (or the user's own recording, or the first generated video of the character the user accepted)
11. update_items {updates: [{ref: from step 10, name: "<name> · voice", add_tags: ["<name>"]}]}; organize_items group with the set
12. The scene on that model: the canonical and the sheet as the character's look, the voice recording as its voice (by its url), and the line in quotation marks after the character's tag. Every later video of the character passes the same recording

## What the job starts from

The jobs the character will do (talk to camera, appear in scenes, front a brand, mascot a product) decide what coverage the set needs. Decide photoreal or designed; they are built differently. Check what exists: approved photos, an earlier character, a style the brand owns. The chosen model's guide gives its reference modes, multi-character tags and voice behavior.

## What makes an AI influencer work

Facts for the user to weigh before building one:

- **Engagement usually trails real creators.** CreatorIQ found Lil Miquela at 0.6% engagement on BMW posts against 3.6% for BMW's human creators, and a 2024 study of about 100,000 posts found human influencers drew more engagement than virtual ones.
- **Fit beats reach.** The best-documented earner, Aitana Lopez, has a few hundred thousand followers and beat human averages on fashion and beauty campaigns, because the persona fits the brands it works with.
- **The persona comes first and stays fixed**: an age, a life, a style, a niche, a point of view, posted steadily, so followers follow someone, not a series of good pictures.

## Invent the person

Write the character before generating anything: age, where they live, what their life plausibly contains, and why anyone would believe them in their jobs. Recognition comes from two or three strong visible marks (the glasses, the gray streak, the always-the-same jacket), not a list of facial features. State ethnicity once at invention; some models default to one appearance. Hair, wardrobe and the state of their room come from the bio, decided once and kept as identity.

## A brought face

Don't invent a real person (approved photos of a founder, a hired actor). Choose the canonical from what exists: the frontal, evenly lit frame showing how the person looks now. Supplied photos disagree (haircut, weight, light), so pick one appearance as canon. Regenerate a canonical from the best photo only when no supplied frame is usable. If the person's own footage exists, a model that drives a character image with a real performance video is the shortest path to motion. The likeness holds best from a recent, sharp, unfiltered, unretouched frame with the whole face visible and the eyes open, and in shots with the face toward the camera, slow motion and framing medium close or closer. The body holds with a full-body photo beside the face. Words that change a body or an age (younger, slimmer) pull the result away from the likeness. Use only the person's own likeness and voice, or ones they have permission for.

## Making a photoreal character real

- Put two or three realism markers in every prompt: visible skin texture and pores; subsurface scattering, the warm translucency where light passes through skin; hair with individual strands catching light; fabric with real weave and drape. Without them the face looks plastic.
- Keep expression understated: a slight smile, a knowing look. Wide eyes and open-mouthed surprise read as generated on sight. Make big expressions as set variants for moments that earn them.
- Don't prompt asymmetry, moles or quirks; models over-render them into caricature. Individuality comes from the markers and the light.
- Describe what you want (skin texture, hair strands, real fabric), not the plastic look to avoid. Several models render the avoided look instead of excluding it.

Pick one of two registers from the jobs. Casual, phone-shot: everyday phone content with deep depth of field, the whole scene sharp. Describe it as "phone camera, deep depth of field", never by device name, which can put the phone in frame. No bokeh, film stocks or cinema lenses; they read as produced. Produced, cinematic: a film stock chosen for skin (Portra's warm rolloff, Vision3's robust tones), a camera body as a dataset selector, shallow focus, textured motivated light. Carry one stock through every generation of the character in that world.

## The reference set

- Start with the canonical: one portrait, the character at their most themselves. Generate every other member of the set from it, passed as the reference, so the set holds one identity instead of drifting. The canonical alone can carry a character through a single video.
- Make coverage as a sheet, not single rolls. Consistency holds better inside one generation than across many, so generate the angles, expressions and distances the jobs need as one grid with the canonical as reference (the model's guide says how it wants a grid prompted and sized). Keep the sheet whole as one item and pass it beside the canonical where a generation needs it: the sheet anchors the variety, the canonical carries the fidelity. Don't cut out a cell to stand alone; generate a needed look at full size from the canonical with the sheet as second reference.
- Check every sheet and variant against the canonical before it joins the set. One drifted member poisons everything generated from it.
- Why references: in a 2026 test with fixed seeds, one reference photo held the face far better than the prompt alone (a median match of 0.78 against 0.53). Training a custom model on the character holds longest, from 15 to 30 images, where a provider offers it; references are the method.
- For video, a sheet reads best on a plain mid-gray background with even soft light and no props: full body from the front and the back plus a head-and-shoulders close-up, so the model separates the person from any place. Crop a close-up from it (`extract_media` crop) as the face's one source and pass it where the face matters most. For a creature or a face that talks, two close-ups, mouth open and closed, keep the mouth from glitching.
- Two characters of very different size in one shot hold their scale from one image showing them together at the right proportion: a composite made from both sheets with image-to-image, passed as a size reference. The prompt states the count ("exactly one rider, one dragon") and that neither is enlarged.
- When the jobs repeat a place, the world is part of the identity: give their room, desk or kitchen references too. Rooms drift as visibly as faces.
- A designed character (a mascot, a drawn figure) holds identity by geometry and style: simple strong shapes, with the family, line, palette and proportions stated once and carried in every reference. Its canonical is a turnaround (front, side and three-quarter) generated as one image so the views agree.

Size the set to the jobs named, and price it before it runs. A canonical plus one sheet covers most single videos. Add world references and extra variants when a job needs them.

## Holding identity in use

Every generation with the character passes the canonical or the variant closest to the shot. The prompt names the character and directs the action; describing their appearance competes with the pixels. For a look no variant covers, generate the variant from the canonical first, check it and add it to the set; don't improvise it inside the scene. A strong style name beside the reference overrides the identity anchors and redraws the face, so carry the style in the canonical instead.

A character also has a state, separate from identity: the torn sleeve from the fence, soot under one eye, hair wet since the rain. State changes once and persists until the story changes it back: name it in every generation after the change, not in the shots before it. State sides as the character's own left and right, never screen left, and check them on the way back. Generations mirror, and a bracelet that swaps wrists is what a viewer notices without knowing why.

## Two or more characters in one scene

Characters stay apart best with a sheet each; one image holding both is the main cause of blending. Use the same layout for each sheet and the same outfit in every panel. To tell them apart, the model needs different wardrobe colors and stated age, build and height, with heights in centimeters and their ratio, repeated in every scene prompt. The prompt counts them ("one Lucy and one Jerry") and says the sheets give identity only, not a layout; otherwise a sheet's panels come back as extra people. Each character keeps their side of the frame from the first frame across shots. Assign hands (which hand holds the remote, whose arm the other holds) and keep them clear of what they are not to touch. A location reference shows the place empty, with the instruction that it gives geography and palette only and the camera finds new positions in it; otherwise its composition becomes the first frame. A recurring prop gets its own sheet the same way, its size and colors fixed.

## What the models get wrong here

| The default | Why it fails | Instead |
|---|---|---|
| Describing the face in words each generation | Appearance drifts, and detailed physical descriptions can trip safety filters | The reference carries the face; the prompt carries the action |
| Quality anchors on a phone-real character | On models whose guidance says anchors push editorial polish, the opposite of a person filming themselves | Realism markers for phone-real; anchors only for produced work |
| One reference for every situation | A portrait forced into full-body scenes or new wardrobe drifts | The variant built from the canonical first |
| Letting each scene generate the voice | Native audio invents a new voice per generation | One kept voice per character (A voice that stays) |
| Multi-character scenes with unlabeled references | The model guesses who is who | The model's reference tags, one per character |

## The order across tools

Make the canonical, the sheet and the variants on one image model, chosen once unless the user names one. It edits from a source image and takes several references, so the sheet and every scene can take the canonical, and its guide describes holding a person across references and edits. Bring in a second model only when the first declines or drifts; each model draws the same reference a little differently. A video model's guide says whether it takes references beside a start frame or the start frame alone. Make one canonical and check it; make another only if the first misses the written person. Make the sheet and each variant as image-to-image generations from the canonical. Every use of the character passes the canonical (and the sheet where the shot needs its range) as a reference, or as the start frame on models that take a start frame only. A speaking character follows the next section. Each result lands through the set's destination link. Fix drift found later in the set (a missing or wrong variant), not by describing harder in a scene prompt. If a character exists only as scattered generations, choose its canonical from them, the one most like the character at their best, and build everything after from it.

## A voice that stays

A "voice recording" here is the library item a model takes the voice from: an audio or video item in which one person speaks.

A video model that makes its own sound gives a speaking character a new, random voice in every generated video. A character who speaks in more than one generated video can keep one voice, as below; a character in a single scene does not need one.

Two ways to keep a voice:
- Inside the generated video, on a video model that takes a voice reference for a character: the character speaks on screen with the lips matching the words. This is simpler when the chosen model has it, and the rest of this section covers it.
- Under the generated video, on any other video model: make every line on a voice model in one voice, bring it in, lay it under the shots on a timeline, and make the generated video silent or set it to volume 0. The lips do not match the words.

How a kept voice works. The model is given the character's look (the canonical first, then more angles from the sheet) and a voice recording of one person speaking clearly, with no music and no other voice. The recording itself is not played; the character says the prompt's new lines in that voice. The same recording passed on every generation is the same voice, in this session or any later one; a different recording is a different voice. The model's guide says how long a recording it takes and how a character and its line are cited in the prompt.

For a character who speaks, in order:
1. Look for a voice recording already kept: `search_library` with query "voice" plus the character's name. A result with that name is the recording from here on; go to step 4.
2. Otherwise pick the voice recording, the first option that exists:
   - the user gave a voice recording, audio or video: use that item (bring it in with `import_media` if it is not in the library);
   - the brand or the character already has a voice on a voice model: make three or four natural sentences in that voice and bring them in as an audio item;
   - neither: make the first generated video of the character with no voice reference, so the model invents a voice. Make it 6 seconds or more, mostly the character talking, in a quiet place with no music. When the user is happy with how the character sounds, that generated video is the voice recording.
3. `update_items` on the voice recording: name "<name> · voice" and `add_tags` with the character's name; then `organize_items` group puts it with the character's images. This is how step 1 finds it in a later session.
4. Every generated video of the character passes that same recording, by its `url`. Put the character's lines in quotation marks right after the character's tag, in a language the model speaks.

Several characters: each has its own look and its own voice recording, cited in the prompt in the order given. Write each line after the tag of the character who says it. The model's guide gives the limits (how many characters, how many with a voice).

## Posting an AI persona

Before an AI influencer posts, give the user these facts to act on:

- TikTok and YouTube ask for their AI label on realistic AI content; Meta labels photoreal AI video and audio and asks creators to mark it. A profile line saying the persona is AI-made, plus each post's AI label, covers both levels.
- In the US, an AI persona that endorses a product needs the same disclosure as a paid human endorser, and the persona should not claim to have used a product it cannot have used. India's ad standards require virtual influencers to say upfront that they are not human.
- The EU AI Act requires AI-generated people and voices to be marked as such from August 2026.
- Disclosure works best early and visible: in the first seconds or the first line, not buried in hashtags.

## The check

The lineup test: a new generation beside the canonical, seen cold, reads as the same person to someone not asked to look for it. The coverage test: the set as it stands can do the jobs named at the start. The recognition test: the distinctive marks are visible in every member at thumbnail size.

## Handover

- Each generation appears in the app as it lands, so the user sees the canonical, the sheet and every scene there without publishing anything.
- Name the canonical, the sheet and each variant for the character with `update_items` ("<name> · canonical", "<name> · sheet") and group them with `organize_items` group, so later work finds them.
- Name a speaking character's voice recording "<name> · voice", tag it with their name, put it in the same group, and state it in the answer (with the voice model and voice if it came from one), so a later session passes the same recording.
- The answer names which refs make up the set, for every later generation to pass.
- Also possible: a fixed voice, a first short scene, the character in other outfits or styles, a set of posts for social, the character talking to camera.
