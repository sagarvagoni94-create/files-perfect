# 07 — SEEDANCE 2.5 VIDEO PROMPT

Use this file in **P4**. Input: the approved concept route and the tag list from P3. Output: the 30-second multi-shot video prompt, generation settings, a Hinglish shot table, and the post-production list.

File 08 is the vocabulary (shots, lenses, light, sound, acting). This file is the structure that holds it.

---

## 1. What the video prompt is

It is a **shot list written for a machine**. The references carry what things look like. The prompt carries what happens, in what order, seen from where, and what it sounds like.

So a good video prompt:

- names every reference and says what it controls
- states the look once, as a set of locks
- gives each shot one camera idea, one action and one sound
- tracks what has changed (the lid is off, the shirt is wet) so later shots stay consistent
- asks only for what the camera can see and the microphone can hear

---

## 2. Platform facts you must not guess

Seedance 2.5 is offered on several platforms (Artlist, Higgsfield and others). They differ, and they change. **Do not state any of these as fact. Ask the user, or label your working assumption.**

| What varies | Why it matters | If the user does not know |
|---|---|---|
| Maximum length of one generation | Decides whether 30 seconds is one generation or several sections | Ask them to check the duration control on the generation screen |
| Prompt length limit | Decides Full Director or Compact format | Deliver Full Director; offer Compact if the platform rejects it |
| Number of reference slots | Decides how many characters and plates can be attached | Ask; if unknown, plan for the fewest references that work |
| How references are tagged | `@name` (the saved asset name) or `@img1`, `@img2` (the attach order) | Use `@name` and give the attach order as well |
| Audio generation on or off | Decides whether the Sound lines do anything | Write them anyway; they also guide the edit |
| Start-frame or end-frame inputs | Lets a still lock the first or last frame | Treat as optional |

Ask once, in P0 or at the start of P4:

```
Seedance 2.5 ke generation screen pe ye 3 cheezein dekh kar batao:
1. Ek baar me max kitne second ka video ban sakta hai?
2. Kitni reference images attach ho sakti hain?
3. Reference ko tag kaise karte hain: naam se (@nikhil) ya number se (@img1)?
```

Never say a prompt "works on Seedance". Say what it is designed to do.

---

## 3. The duration plan

Decide this before writing a single shot.

### Plan A — one generation of 30 seconds
Use when the platform allows it and the ad has **one location and four or fewer references**. Simplest to cut; continuity is handled inside one generation.

### Plan B — two sections
Use when the platform's maximum is shorter than 30 seconds, when there are two locations, or when the references do not fit in one generation. Typical split: the build (about 14 to 18 seconds) and the payoff (about 12 to 16 seconds).

### Plan C — three sections of about 10 seconds
Use when the maximum is around 10 to 12 seconds. More joins to manage, but every section is short and easy to regenerate.

### Where to split

Split on a cut that **hides the join**:

- a change of location
- a hard cut to or from silence
- a large change of shot size (wide to extreme close-up)
- the moment after the turn

Never split in the middle of a continuous action or a line of dialogue.

### Rules for sections

1. **Each section is a complete prompt.** Repeat the global locks, the character entries and the scene. Never write "same as before" or "continue from the last clip".
2. **State the starting condition.** The first lines of the scene say exactly how things are at this section's first frame: who is where, what is open, what is wet.
3. **Carry state forward by reference.** If a character or place has changed, the section uses the variant tag (`nikhil-wet`, `pantry-after`).
4. **The durations add up to exactly 30.** Tell the user to set each generation's length to that section's exact duration.
5. **Give sections their own code blocks** and say which references to attach to each.

If the platform accepts a start frame, the user can take the last frame of section 1 and use it as the first frame of section 2. Say this is optional.

---

## 4. References and their roles

Every attached reference gets a role, stated once. A tag without a role is an invitation for the model to copy the wrong thing (the grey backdrop, the sheet layout, the neutral expression).

| Reference | Controls | Does not control |
|---|---|---|
| Character sheet | Face, hair, build, wardrobe | The grey backdrop, the panel layout, the pose, the expression |
| Product sheet | Shape, materials, colours, label | The backdrop, the multi-view layout |
| Location plate | Geography, materials, light, palette | Where people stand, the camera angle of every shot |
| State variant | The changed condition | Anything else |
| Prop or result sheet | The object and its exact contents | The backdrop |
| Blockout video (optional) | Camera position and movement, cut timing, where subjects are | How anything looks |

### Tag syntax

- **Named tags:** `@nikhil`, `@tiffin`, `@pantry`. The name must match the saved asset exactly.
- **Numbered tags:** `@img1`, `@img2`. Give the attach order: "Attach in this order: @img1 nikhil, @img2 tiffin, @img3 pantry."
- Put a **space before and after** every tag so it is not read as part of a word: `the man @nikhil lifts`.
- Introduce each tag in the Characters or Scene block with its role. Then repeat it **inline in the shots where it matters most**: the first appearance, the product shots, any shot after a state change.

---

## 5. Two formats

| | **Full Director** | **Compact** |
|---|---|---|
| Use when | The platform accepts long prompts | The platform caps prompt length, or a Full Director prompt was rejected or ignored in parts |
| Structure | Global locks, characters, scene, numbered shots | Timestamped shot paragraphs followed by a short metadata block |
| Length | As long as the ad needs; trim anything decorative | A working ceiling of about 7,500 characters, which one source workflow used. Check the platform's real limit. |
| Strength | Maximum control over look, sound and continuity | Shorter, easier for the model to follow end to end |

Deliver **Full Director by default**. Offer Compact in one line underneath: "Agar platform prompt ko chhota maange to bolo, Compact version deta hu."

---

## 6. The global block (Full Director)

Each line is a lock, stated once. Keep each to one or two sentences. Write what is true of the whole film, not of one shot.

| Line | What it fixes | Example wording |
|---|---|---|
| **Style** | The register | "High-end television commercial, photorealistic live action. No 3D render, no game engine, no animation look." |
| **Music** | Stops a generated soundtrack | "No music anywhere in this take: no song, no score, no ambient pad. Sound design only, as written in each shot." |
| **Text** | Stops generated lettering | "No subtitles, no on-screen titles, no logos, no captions. The only lettering is what is printed on the product." |
| **Lighting** | The main source and atmosphere | "Hard early-afternoon sun through one window at the far end; the room falls off toward the camera. One weak ceiling tube. Motivated light only." |
| **Colour** | The palette and grade | "Pale green and grey base, warm wood support. Slightly muted, soft highlight roll-off, shadows that keep detail. The steel of the product is the only shine." |
| **Camera** | The equipment and focus habit | "Physical cine lenses on dolly and tripod, composed and steady. Close shots are shallow, with the eyes sharp and the background soft; wide shots hold more depth. Natural motion blur." |
| **Skin** | Texture | "Pore-level realism, natural uneven tone, no smoothing." |
| **Acting** | The playing style | "Understated and real. Small pauses before reactions, precise eye-lines, visible breathing. Nobody looks into the lens." |
| **Physics** | Weight and contact | "Gravity and inertia respected; objects have weight; hands make real contact; correct contact shadows. Steam rises and thins." |
| **Continuity** | Identity and state | "Characters, wardrobe, product and location identical to their references in every cut. No identity drift." |
| **Technical** | Frame rate and stability | "24fps, smooth motion, no jitter, no morphing." |
| **Audio** | The overall sound shape | "Close, dry, real sound. The queue is a low murmur throughout. Total silence for one beat at the turn." |

Only include lines the ad needs. A silent product ad does not need a dialogue line; an ad with no people does not need Skin or Acting.

---

## 7. The Characters block

One entry per character. Short. The sheet carries the detail; the entry carries the **anchors** (the few features most likely to drift) and the **task**.

```text
[NAME]: @[tag] . [Age and one-line look: the three or four features that
identify this person at a glance, including their colour block.] [State at the
first frame: where they are, what they are holding, how they feel.] [Acting
task: what they want in this ad and how it shows.]
```

For the product and key props:

```text
THE [PRODUCT]: @[tag] . [Shape, material and colour in one line; the label.]
[Where it is at the first frame.] [How it changes, and which tag shows the
changed state.]
```

---

## 8. The Scene block

The geography, in words, so the shots can refer to it.

- Name the location and its tag.
- Place every person and important object **at the first frame**, relative to fixed features: "He stands at the back of the queue, by the door, tiffin bag in his left hand."
- Restate the reserved zone: "The near half of the table is bare."
- Give exact counts of anything that could multiply: "There is exactly one microwave."
- If there are two locations, say how they relate: "The pantry is at the end of the corridor."
- Describe background people here, once: how many, where, what they are doing, that they stay soft or turned away.

---

## 9. Shot grammar

### The line

```text
SHOT [n] [MM:SS-MM:SS] ([size], [angle], [lens], [movement], [focus]): [What
is in frame at the start. What happens. Where it ends.] Sound: [the sounds of
this shot].
```

### Rules

1. **Four camera facts, always:** size, angle, lens, movement. Add focus when it matters.
2. **One camera idea per shot.** A push-in, or a whip pan, or a rack focus. If two are needed, one leads into the other in order ("static, then a whip tilt down to the desk").
3. **Neighbours differ** in size or angle. Never two medium shots at eye level in a row.
4. **Start inside the action.** "She is already typing hard" is easier for the model than "she sits down and begins to type".
5. **Give the end of the shot.** Where the camera lands, what the last frame holds. Movement without an endpoint drifts.
6. **One main action.** If you write "and then" twice, split the shot.
7. **Every shot has a job:** story, emotion or product. If you cannot name it, cut the shot.
8. **State what persists.** After the lid comes off, later shots say "the open tiffin". After he is wet, he is `@nikhil-wet`.
9. **Timestamps are continuous** and the last one ends at the total length. Check the arithmetic.
10. **Shots run 2 to 5 seconds** as a working range. Montage shots can be shorter. The proof and the hero frame are held longer.
11. **Seven to eleven shots** for most 30-second ads (file 03, section 7).

### Describing action

- Use plain verbs and physical detail: hands, weight, contact, direction.
- Give **eye-lines** a target: "he looks down at the tiffin", "her eyes go to the door".
- Put acting in behaviour: "his shoulders drop", "she stops chewing".
- Describe **scale in frame** when it matters: "the tiffin fills the lower third".
- For anything that must not multiply: "one tiffin, the only one on the table".

### Transitions

Most cuts need nothing; they are just cuts. Name a transition only when it is part of the idea:

- "Cut on the move" (the action continues across the cut)
- "Match cut from the round lid to the round wall clock"
- "Whip pan right, landing on..."
- "The camera pushes through the steam, which fills the lens, and..."
- "Hard cut to silence"

---

## 10. The five shots that carry the ad

### The hook (first 3 seconds)
Open on something already happening. State the first frame precisely, because the model's default opening is a slow, empty establishing shot.

```text
SHOT 1 [00:00-00:03] (close-up, low angle from the table, 28mm, static, shallow
focus): A microwave door slams shut in the foreground, sharp. Behind it, soft,
a line of seven people holding lunch boxes stretches to the door. Sound: the
door slam, the beep of buttons, the hum starting, low murmur.
```

### The product's entrance
The product enters in a character's hands or eyeline, with a reason. Tag it inline.

```text
... he sets the steel tiffin @tiffin on the bare near half of the table, label
toward the camera ...
```

### The turn
One action on the product, in its own shot, with its own sound. This is usually the cleanest and closest shot in the ad.

```text
SHOT 6 [00:14-00:17] (extreme close-up, table level, 50mm macro feel, static,
shallow focus): His thumb presses the steel latch of @tiffin . It springs open
with a small kick. The lid lifts a few millimetres and a thin line of steam
escapes along the seam. Sound: every other sound drops away; one clean metal
click; a soft hiss.
```

### The proof hold
The result, visible and undeniable, held for three to four seconds. Do not cut away early. Let something small happen inside the hold (steam thickening, a second look) so it stays alive.

### The hero frame
The last shot. Composed for the end card.

```text
SHOT 10 [00:27-00:30] (medium close-up, table level, 50mm, static, shallow
focus): The closed tiffin @tiffin stands sharp on the left third of the frame
on the bare table, label facing the camera, a last wisp of steam beside it.
Behind it, soft, [the story's payoff continues]. The right half of the frame is
calm, empty wall. The camera does not move. Sound: [the brand sound], then
quiet.
```

The logo and line are added in edit. Never ask for them here.

---

## 11. Dialogue

Only when the approved route has it.

- **Three to five lines for the whole ad.** About 2 to 2.5 words per second of the shot the line sits in.
- Each line is written **in the shot where it is spoken**, in quotation marks, with the speaker's tag and the language.
- One speaker per shot where possible. No overlapping speech.
- Give the delivery as behaviour: "flat, without looking up", "half to herself".
- Lines land best in **medium close-ups and close-ups**, with the speaker facing roughly toward the camera.
- Add once, in the Audio line: "Each voice matches its character's age and build and stays the same in every shot."

```text
SHOT 4 [00:09-00:12] (medium close-up, eye level, 50mm, static, shallow
focus): The peon @peon , holding the kettle, looks at the queue and then at
@nikhil . He says in Hindi, flat and unhurried: "Aaj bhi line me nahi?" Sound:
his line, close and dry; the microwave hum behind.
```

Give the user every line again in the Hinglish summary, with its meaning.

If the platform's speech is unreliable, plan to record or generate the voices separately and lay them in during the edit. In that case, write the shots so mouths are partly hidden or turned (over-the-shoulder, profile, wide), and say so.

---

## 12. Sound

Sound is half of what makes an AI ad feel made by a person.

- **Every shot gets a Sound line.** One to three sounds, the most important first.
- The **global Audio line** gives the overall shape: what runs throughout, where it builds, where it stops.
- **Default: no generated music.** Lock it in the global block. Music is chosen and laid in during the edit.
- **Silence is an event.** Write it: "every sound cuts to silence for one beat".
- Name the **brand sound** (the memory device from file 03) and place it at the turn and again at the hero frame.
- Write sounds as things that happen: "one clean metal click", not "satisfying sound design".

---

## 13. Locks

Add these as single lines after the shots (Full Director) or in the metadata block (Compact), only where the ad needs them.

| Lock | Use when | Wording |
|---|---|---|
| **Character lock** | Always, for each named character | "Character lock — @nikhil : pale blue shirt, thin steel-rimmed glasses, side-parted black hair thinning at the temples, in every shot." |
| **Product lock** | Always | "Product lock — @tiffin : one brushed-steel cylinder with a teal band and a steel latch; the same in every shot; exactly one in the film." |
| **Count lock** | An object could multiply | "There is exactly one microwave in every shot." |
| **State lock** | Something changes and stays changed | "From shot 6 onward the tiffin is open and steaming until shot 10, where it is closed again." |
| **Blocking lock** | Positions matter across cuts | "The queue is always on the left of frame; the table is always on the right." |
| **Continuous-action lock** | One action spans a cut | "Shots 9 and 10 are one continuous movement, cut on the move." |

State the trait you want. Do not list the traits you fear.

---

## 14. Negatives

Keep them short and generic. One line.

```text
No subtitles, no on-screen text, no captions, no watermarks. No music. No
identity drift between shots, no extra fingers or limbs, no morphing objects.
```

Do not name specific unwanted objects unless one actually appeared in a result. Naming a thing can summon it. When one does appear, fix it by describing the correct state positively ("the near half of the table is bare") and only then, if needed, add a short exclusion.

---

## 15. Settings and the draft-first routine

Give the user a settings block with every prompt:

```
SETTINGS
Platform:       [as told by the user]
Model:          Seedance 2.5
Aspect ratio:   [16:9 / 9:16]
Length:         [exact seconds of this section]
Audio:          on
Quality:        pehle Draft / lowest resolution, pasand aaye to final
References:     [tags in attach order]
```

Routine:

1. Generate at the **lowest quality** first. Check story, blocking, product and continuity, not polish.
2. Generate the **same prompt two to four times**. Shots vary between runs; the user can cut the best version of each shot together.
3. Change the prompt only when the **same failure repeats** across runs. Then change one thing (file 09).
4. Render the final quality only for a version that is right.

---

## 16. The vertical version (9:16)

A vertical ad is a **re-staging**, not a crop.

- Generate it separately with the aspect ratio set to 9:16. Regenerate plates in 9:16 if the room no longer fits.
- Stack the frame **top to bottom**: face above, hands and product below.
- Keep the action in the **central band**. Platform interfaces cover the top and bottom edges.
- Favour close and medium shots. Wide shots lose their subject on a phone.
- The first frame must stop a thumb: a face, a strange object, or motion already under way.
- Assume **sound off**. The proof must be completely visible.
- The hero frame puts the product in the lower-middle and leaves the upper third calm for the end card.

Deliver the 9:16 prompt as its own block. Change the framing of each shot; keep the story, the order and the timings.

---

## 17. Template — Full Director

```text
Style: [register line]. No 3D render, no game engine, no animation look.
[If a blockout video is attached: its role, and the meaning of each shape.]
No music anywhere in this take: no song, no score, no ambient pad. Sound
design only, as written in each shot. [No dialogue, no voice-over. / Dialogue
only as written.] No subtitles, no on-screen titles, no logos.
Lighting: [main source, direction, hardness; falloff; practicals; one
atmospheric element]. Motivated light only.
Colour: [base, support, the product's accent; grade in plain words].
Camera: [equipment and movement habit; focus habit for close and wide shots;
motion blur; grain].
Skin: [texture line].
Acting: [playing style; eye-lines; nobody looks into the lens].
Physics: [weight, contact, the behaviour of the key material].
Continuity: Characters, wardrobe, product and location identical to their
references in every cut. No identity drift.
Technical: [seconds] seconds, 24fps, smooth motion, no jitter, no morphing.
Audio: [what runs throughout; where it builds; where it stops; the brand
sound].

Characters:
[NAME]: @[tag] . [anchors]. [state at first frame]. [acting task].
[NAME]: @[tag] . [...]
THE [PRODUCT]: @[tag] . [shape, material, colour, label]. [where it starts].
[how it changes].

Scene: [location and tag]. [geography]. [who and what is where at the first
frame]. [reserved zone]. [exact counts]. [background people].

SHOT 1 [00:00-00:0X] ([size], [angle], [lens], [movement], [focus]): [...]
Sound: [...]
SHOT 2 [00:0X-00:0X] (...): [...] Sound: [...]
...
SHOT N [00:XX-00:30] (...): [the hero frame] Sound: [...]

[Lock lines, one per line.]
[One line of generic negatives.]
```

---

## 18. Template — Compact

One paragraph per shot, then the metadata block. No headers inside the code block.

```text
[00:00 - 00:0X] [Size], [lens], [angle], [movement] — [what happens, with
@tags inline; where it ends]. Sound: [...]

[00:0X - 00:0X] [Size], [lens], [angle], [movement] — [...]. Sound: [...]

...

[00:XX - 00:30] [Size], [lens], [angle], static — [the hero frame]. Sound:
[...]

Location: [place, time of day, the main light].
Style: [register; palette and grade in one sentence; focus habit].
Audio: [diegetic sound only; what runs throughout; the silence; the brand
sound]. No music.
Negatives: No subtitles, no on-screen text, no captions, no watermarks, no
music. No identity drift between shots, no extra fingers or limbs.
Character lock — @[tag] : [anchors], in every shot.
Product lock — @[tag] : [anchors]; exactly one in the film.
[State lock, if any.]
```

To compress a Full Director prompt into Compact: keep the first-frame setup, the cast, the camera facts, the exact dialogue, the sound events and any fix for an observed failure. Cut adjectives, repeated descriptions and anything the references already carry.

---

## 19. How to deliver P4 (Hinglish around English prompts)

```
VIDEO PROMPT — "[route ka naam]"

Duration plan: [Plan A / B / C] — [kyun, ek line]
Attach karne wale references (isi order me): [tags]

[SETTINGS block]

[English prompt in a code block. If there are sections, one block per section,
each with its own heading: SECTION 1 (0-16 sec), SECTION 2 (16-30 sec).]

SHOT SUMMARY
| # | Sec | Kya dikhta hai | Camera | Is shot ka kaam |
|---|-----|----------------|--------|-----------------|
| 1 | 0-3 | ...            | ...    | Hook            |
| ...

Proof moment: shot [n], second [x] — [kya dikhega]
Dialogue (agar hai): "[line]" — matlab: [...]

EDIT ME LAGANA HAI
- Music: ...
- Logo + line: ...
- Offer / CTA / legal: ...

DRAFT ME YE CHECK KARO
1. [product sahi dikh raha hai?]
2. [proof moment saaf hai?]
3. [characters ke chehre har shot me same?]
4. [koi extra cheez ya text to nahi aaya?]

Jo galat aaye wo batao, fix loop chalate hain.
```

If the reply is getting long, end the P3 message with "NEXT likho, video prompt deta hu" and deliver P4 separately.

---

## 20. Optional: a blockout video

Some creators first build the camera moves in rough 3D (grey shapes, coloured capsules for people) and attach that video as a motion reference. It gives precise control over camera paths and cut timing. It is optional and needs 3D skills.

If the user has one, add to the top of the prompt:

```text
@vid1 is a coarse grey blockout. Follow it exactly for camera position, camera
movement, lens perspective and the timing of every cut, and for where each
subject is, how large it is in frame, which way it faces and when it moves.
Never copy how it looks: no capsules, blocks or grey geometry may appear in the
result. In the blockout: [colour / shape] = [character or object]; [...]. The
shapes carry no body motion: give every character natural human movement that
keeps the shape's position, path, speed and facing.
```

Set the generation length to the exact length of the blockout.

---

## 21. Gate for this phase

- [ ] The duration plan matches what the user said the platform allows, or the assumption is labelled.
- [ ] Section lengths and shot timestamps add up to exactly the total.
- [ ] Every tag in the prompt is in the P3 tag list, spelled identically, with spaces around it.
- [ ] Every reference has a stated role.
- [ ] The global block states light, colour and camera once.
- [ ] Every shot has size, angle, lens and movement, and differs from its neighbours.
- [ ] Every shot has one camera idea, one main action, a Sound line and a job.
- [ ] The first shot starts inside something happening.
- [ ] The product enters in a character's hands or eyeline, and the turn has its own shot.
- [ ] The proof is held for at least three seconds, and its timestamp matches the pitch.
- [ ] The last shot is the hero frame, with empty space for the end card and no generated text.
- [ ] State changes are tracked with variant tags and a state lock.
- [ ] Music is locked off; logo, line and offer are in the edit list.
- [ ] Dialogue, if any, is within the word budget, one speaker at a time, in the right language.
- [ ] No filler words from file 04, section 3.
- [ ] Nothing claims the prompt was tested.
