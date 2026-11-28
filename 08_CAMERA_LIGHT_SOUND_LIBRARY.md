# 08 — CAMERA, LIGHT, SOUND LIBRARY

Use this file in **P4**, alongside file 07, and in **P3** when you choose the camera and light of a location plate. File 07 is the structure of the video prompt. This file is the vocabulary you fill it with: shot sizes, angles, lenses, focus, movement, light, colour, sound and acting.

It is a menu. Nothing goes into a prompt because it is on the list. Start from the shot's job (story, emotion or product), then choose the one entry that does that job.

---

## 1. How to choose

Ask three questions for every shot, in this order:

1. **What must the viewer notice?** This decides the size and the focus.
2. **How should they feel about it?** This decides the angle, the lens and the light.
3. **What changes during the shot?** This decides the movement. If nothing changes, the camera stays still.

A static shot is a decision, and usually a strong one. Big-brand commercials are mostly composed, steady frames with one or two moves placed where the story turns.

**The budget for one 30-second ad:**

| Element | Budget |
|---|---|
| Focal lengths | Three, used consistently |
| Signature camera moves | One or two |
| Main light sources | One per location |
| Atmosphere (steam, haze, dust, rain) | One |
| Slow motion | One use, three seconds at most |
| Colours that stand out | One, and it belongs to the product |

---

## 2. Shot sizes

| Size | What is in frame | What it is for |
|---|---|---|
| **Extreme wide** | The place; a person is small in it | Scale, isolation, geography. At most once per ad, and never as an empty opening. |
| **Wide** | The whole body and the room around it | Who is where; physical comedy; the layout before the story tightens |
| **Medium wide** | Knees up | A person doing something with their whole body; two people with space between them |
| **Medium** | Waist up | Hands and face together: carrying, handing over, sitting down |
| **Medium close-up** | Chest up | Dialogue, a reaction with a little context |
| **Close-up** | A face, or the product filling most of the frame | Emotion; product identity |
| **Extreme close-up** | One feature: an eye, a thumb on a latch, bubbles rising | The turn; texture; a single sound made visible |
| **Insert** | A detail inside the scene: a hand on a handle, a clock face | The action that matters, removed from everything else |
| **Over-the-shoulder** | A soft shoulder in the foreground, the other person or the product beyond it | A relationship; the witness's view |
| **Point of view** | What the character sees | The product from the user's own position |
| **Two-shot** | Two people in one frame | Contrast between them: the one with the product and the one without |
| **Top-down** | Straight down onto a surface | Food, a layout, a ritual, hands at work |

**Write the size as a boundary, not only as a label.** "Framed from the chest up", "the bottle fills the lower third", "her face fills the frame from eyebrows to chin". The model reads a boundary more reliably than a term.

---

## 3. Angle and height

| Angle | What the viewer feels | Use it for |
|---|---|---|
| **Eye level** | Equal, conversational | Most dialogue and reactions |
| **Slightly low** (camera at chest, looking up a little) | Quiet confidence | The hero after the turn |
| **Low angle** | Power, size, comedy when used on something small | A hook; a product made monumental for one shot |
| **Slightly high** | We see onto surfaces; the person is a little smaller | Food and objects on a table; someone stuck in the problem |
| **High angle** | Overview, vulnerability | The whole mess before the product fixes it |
| **Top-down** | Order, pattern, appetite | Food, tools, a tidy result |
| **Floor level** | The world towers | Pets, children, shoes, floors |
| **Table or counter level** | The product's own eye level | The entrance, the turn, the hero frame |
| **Tilted horizon** | Something is wrong | Rarely. Only when the "before" world is off balance, and it is level again after the turn. |

Height changes an image more than almost anything else, and it is the thing most often left out. Always state it.

---

## 4. Lenses

| Lens feel | What it does to the picture | Use it for | Watch for |
|---|---|---|---|
| **18–24mm** | Wide and deep; near objects look large; rooms look bigger | Rooms, physical comedy, impossible viewpoints | Faces near the camera or the frame edge stretch. Ask for straight vertical lines. |
| **28–35mm** | A natural wide view with context | Medium shots; moving with a person; the working lens of most ads | Nothing much; it is the safe choice |
| **50mm** | Close to how the eye sees | Neutral close shots; the product on a table | Can look plain if the light is flat |
| **85mm** | Flattering compression; the background melts | Faces, reactions, the product as a portrait | Needs distance; the room disappears |
| **100mm macro** | Tiny things become large; focus is paper-thin | Texture, a latch, droplets, powder, stitching | Only one thing can be sharp; say which |
| **135mm and longer** | Strong compression; an observer far away | A witness watching from across a room; a queue stacked into a wall of people | Movement looks slower and flatter |

Rules:

- **Pair the lens with a distance and with what is sharp.** "85mm from two metres, chest up, eyes sharp, the wall behind fully soft."
- **Pick three focal lengths for the ad** and stay with them: for example 28mm for the room, 50mm for the product, 85mm for faces.
- **The numbers describe the picture you want. They are not guaranteed controls.** If a result ignores the lens, describe the effect instead: how large the foreground is, how much room is visible, how soft the background is.
- A wide lens close to a face reads as comedy or unease. A long lens far from a face reads as observation or tenderness. Choose on purpose.

---

## 5. Focus

| Focus decision | Wording | Use it for |
|---|---|---|
| **Deep focus** | "Everything from the foreground to the far wall is readable" | Geography; a gag where the background matters |
| **Shallow focus** | "Her eyes are sharp; everything behind her is soft" | Faces; the product |
| **Rack focus** | "Focus starts on the steam in the foreground and moves to the faces behind it" | Linking a cause to its effect. It counts as the shot's one camera idea. |
| **Product sharp, person soft** | "The bottle is sharp on the left third; he is a soft shape behind it" | The hero frame |
| **Foreground occlusion** | "A soft, dark door frame fills the left edge of the frame" | Depth; the feeling of watching unobserved. One per shot. |

Always say **what is sharp**. "Shallow depth of field" alone lets the model choose, and it often chooses the wrong thing.

---

## 6. Camera movement

Write a move as **equipment with a start, a speed and an end**. "Smooth camera motion" is a style and produces drift. "The camera travels forward half a metre on a dolly, slow and even, ending on a close-up" is an instruction.

| Move | How to write it | What it says | Where it earns its place | Risk |
|---|---|---|---|---|
| **Static** | "The camera does not move." | Confidence; observation | Comedy, the proof hold, the hero frame | None. The most underused choice. |
| **Push-in** | "The camera travels forward about half a metre on a dolly, slow and even, ending on..." | Attention tightening; a realisation | The beat before the turn; a face deciding | It is the default move of generic ads. Use it once. |
| **Pull-out** | "The camera physically travels backward, revealing..." | Context arriving; release | Revealing the consequence; a misdirect | Models turn it into a zoom. Say "physically travels". |
| **Track** (sideways) | "The camera travels left along the counter at walking pace, parallel to the queue, ending on..." | Passing along a row; time; comparison | A queue, a shelf, parallel paths | Needs an endpoint |
| **Follow** | "The camera follows one metre behind him at shoulder height, steady." | We enter the space with the character | The hero arriving | Wobble, if "steady" is not stated |
| **Pan** | "The camera turns right on its axis, from the door to the table." | Two things in one space are connected | A look followed to its target | Slow pans wander. Give both ends. |
| **Tilt** | "The camera tilts up from his hands to his face." | From action to feeling | After the turn | Give both ends |
| **Whip pan** | "A whip pan right, fast with motion blur, landing on..." | Energy; comic timing; a transition | Between two beats of a comedy; into the turn | The landing smears. Say exactly where it lands. |
| **Crane or jib** | "The camera rises one metre, from table height to above his shoulder." | Opening out; closing down | From the product up to the room it has changed | Decorative if nothing is revealed |
| **Handheld** | "Handheld on the shoulder: small natural corrections, a slight breathing movement." | Presence; documentary truth; tension | The pressure before the turn; real-life observation | Conflicts with "stable". Choose one per shot. |
| **Arc** | "The camera travels a quarter circle around the bottle, from front to side." | A second side is revealed; the world turns | The product after the turn | A full circle looks like a turntable render. Stop at a quarter. |
| **Macro glide** | "The camera slides ten centimetres along the surface at macro distance." | Material, appetite, craft | Texture shots; food | Only one plane is sharp |
| **Zoom** | "The camera position is fixed. The lens zooms in slowly from waist-up to chest-up." | A watching eye; a 1970s feel. Fast: comic emphasis. | A deadpan reaction | Models add travel. Say the position is fixed. |
| **Impossible move** | "The camera passes through the steam, which fills the lens..." | Surprise | A hook or one transition. Once per ad. | Unclear if the path is not described step by step |

Rules:

1. **One move per shot.** If two are needed, they happen in order: "static, then a whip tilt down to the desk".
2. **Use speed words that mean something:** barely perceptible, slow and even, walking pace, brisk, sudden.
3. **Movement that follows an action is invisible.** Movement with no cause is what the viewer notices as "AI camera".
4. **After a moving shot, a still one.** Contrast makes both stronger.
5. **The turn and the proof are almost always static.** The product is moving; the camera lets it.

---

## 7. How shots join

| Join | What it is | Use it for |
|---|---|---|
| **Size jump** | Wide to extreme close-up, or the reverse | The turn. A cut that also hides a join between two generations. |
| **Action, then reaction** | What happened, then the face that saw it | The witness. This pair is the core of most ad comedy. |
| **Wide, then insert** | The scene, then the one detail that matters | The product's entrance |
| **Cut on the move** | The action starts in one shot and finishes in the next | Energy; continuity between two angles |
| **Match cut** | Two shots joined by a shared shape, movement or sound | A lid and a clock; a pour and a rainfall. One per ad. |
| **Look, then object** | A person looks off frame; we cut to what they see | Makes the viewer want the product before seeing it |
| **Hard cut to silence** | Picture and sound both change at once | The turn |

**Neighbours differ.** Two consecutive shots change by at least two steps of size (wide to medium close-up) or by a clear change of angle. A small change looks like a mistake.

**Keep screen direction.** If the queue is on the right of frame and the table on the left in the wide shot, they stay there in every shot. State it once as a blocking lock (file 07, section 13). If a person looks left to right at something, the next shot shows that thing from the matching side.

**The pattern most ads are built from:**

```
wide (the problem) → medium (the person) → extreme close-up (the turn)
→ close-up (the proof) → medium close-up (the witness) → hero frame
```

---

## 8. From the shot's job to the choice

A starting point for each beat of the architecture in file 03. Change it when the story asks for something else.

| Beat | Size | Angle and lens | Movement | Light | Sound |
|---|---|---|---|---|---|
| **Hook** | Close-up or an impossible viewpoint | Low or object level, 24–28mm | Static, or already moving | The scene's light, undramatic | A sound first, before we understand the picture |
| **Pressure** | Mediums that get tighter | Eye level, 35mm | Track or handheld; shots shorten | The same; no change yet | Layers building |
| **Product entrance** | Medium with hands | Table level, 35–50mm | Static | The product sits in the cleanest light in the frame | The object touching the surface |
| **Turn** | Extreme close-up | Object level, 50mm or macro | Static | A highlight on the part that moves | Everything else drops; one clean sound |
| **Proof hold** | Close-up | Level or slightly high, 50mm | Static, or a barely perceptible push | Light from behind or the side, so steam, liquid or texture shows | Soft and continuous |
| **Witness** | Medium close-up | Eye level, 85mm | Static | Unchanged | Near silence |
| **Button** | Close-up or medium | Eye level | Static | Unchanged | One small sound |
| **Hero frame** | Medium close-up of the product | Table level, 50mm | Static | The scene's light; a contact shadow | The brand sound, then quiet |

---

## 9. Photographing the product

Each material has one or two things that make it look real. Name them.

| Material | What makes it real | Light that shows it | Sounds it makes |
|---|---|---|---|
| **Brushed or polished metal** | One long soft highlight down one side, a darker reflection on the other, a contact shadow | A large soft source from the side; something dark for the other side to reflect | Click, ring, slide, a dull knock on wood |
| **Glass and bottles** | A bright line on one edge, a dark line on the other; the liquid's level line; condensation beads of different sizes | From behind or behind-and-to-the-side | Clink, cap twist, a short hiss |
| **Liquid being poured** | Thickness and speed; the size of the splash; small bubbles | Backlit, so the liquid glows from inside | Pour, glug, fizz |
| **Hot food** | Steam (see below); a moist sheen; uneven, hand-made shapes | Side or back light; a darker background | Sizzle, hiss, crunch, a spoon on steel |
| **Cold things** | Condensation, frost at the edges, a drop running down | Cool side light | Ice, a can opening |
| **Fabric** | A readable weave; folds with weight; fine fuzz at the edges | Low, raking side light | Rustle, a zip, a snap of cloth |
| **Skin and cosmetics** | Pores still visible under the product; the product has thickness and a slight sheen | Soft, from the front and to one side | A cap, a pump, a soft tap of fingers |
| **Matte plastic and electronics** | A broad soft highlight; crisp edges; clean surfaces | A large soft source | Click, hinge, a soft tap |
| **Leather and shoes** | Creases where it bends; grain; stitched edges | Raking light | Sole on floor, lace pulled tight |
| **Printed packs** | The print comes from the reference and is never redrawn | Soft and even on the label; no glare across the name | Tear, crinkle, a box opening |

**Steam, smoke, breath, dust and spray are only visible against something darker, with light coming from behind or the side.** If the proof depends on steam, design the shot so the steam rises in front of a shadowed part of the room. Steam in front of a bright wall disappears.

**Screens.** Generated interfaces come out as nonsense. Show a phone or laptop from an angle where the screen is a glow on a face, or keep the screen dark. The real interface is added in the edit.

Product rules:

1. The product gets the **cleanest light in the frame**. It is never the dirtiest or darkest thing in the shot.
2. It sits on **a real surface with a contact shadow**. It does not float, glow or rotate in empty space.
3. A **hand gives it scale**. Without one, it changes size between shots.
4. The **label faces the camera** at the entrance and in the hero frame.
5. Meet the product **the way the character meets it**: from the desk, from inside the bag, over a shoulder. Three identical three-quarter product angles in one ad is a catalogue.

---

## 10. Light

### Sources

Every light in the ad comes from something in the scene. Choose one main source per location.

| Source | Quality | What it tells the viewer |
|---|---|---|
| **Window, direct sun** | Hard; a bright patch with edges | A time of day; heat; afternoon |
| **Window, overcast or facing away from the sun** | Soft; gentle falloff; cool-neutral | Calm; morning; honesty |
| **Open door** | A strip of light across the floor | Someone arriving or leaving |
| **Ceiling tube light** | Flat, from above, faintly green-white | Office, shop, hostel, late evening |
| **Pendant or bulb over a table** | A warm pool with dark edges | A home meal; closeness |
| **Table or bedside lamp** | Low, warm, short reach | Night; privacy |
| **Phone, laptop or television** | Cool light on a face, slightly changing | Alone and awake |
| **Open fridge** | Cold light from one side | Midnight; a comic reveal |
| **Streetlight** | Hard, from above, orange or white | A night street |
| **Shop sign or coloured bulb** | Coloured spill on one side | A market, a festival, nightlife. Check it against the product's colour. |
| **Flame: stove, candle, diya** | Warm, low, moving | Cooking; ritual |

### Direction

| Direction | Effect | Use it for |
|---|---|---|
| **Front** | Flat and open; everything visible | Reference sheets. Rarely in the film. |
| **Side** (from 45 to 90 degrees) | Shape and texture | The default for faces and products |
| **Back or rim** | An edge of light that separates the subject from the background; makes steam, liquid, hair and dust visible | The proof shot of anything hot, wet or airborne |
| **Top** | Dark eye sockets; institutional | Offices and shops, softened by a second source |
| **From below** | Unnatural | Only when the source is really there: a screen, a fridge, a fire |

### Hardness and contrast

- **Hard light** has sharp shadow edges: sun, a bare bulb. It reads as heat, energy, honesty, or harshness.
- **Soft light** has gradual shadow edges: an overcast sky, a curtain, light bounced off a wall. It reads as calm, care and appetite.
- State contrast in plain steps: "the shadow side of the face is about a stop darker" (gentle) or "two to three stops darker" (dramatic).
- Shadows **keep their detail**. A shadow crushed to black looks like a filter.

### Time of day

| Time | The light | Fits |
|---|---|---|
| **Early morning** | Low and soft, cool turning warm, long shadows, a little haze | Routines, tea, school, the commute |
| **Late morning** | Clear and neutral, medium shadows | Work, errands, shops |
| **Early afternoon** | High and hard, short shadows, heat | Lunch, the street, the office |
| **Late afternoon** | Lower and warmer, longer shadows | Coming home, play, a break |
| **Last hour of sun** | Very low and golden | Used so often that it reads as "an advertisement". Use it only when the story happens then. |
| **Dusk** | Cool ambient light; lamps coming on | Arrival, anticipation |
| **Night interior** | Pools of light from lamps, dark in between | Closeness, late work, a secret |
| **Overcast or monsoon** | Soft and grey; wet, reflective ground | Comfort and relief |

Choose the time the story happens at, not the prettiest one.

### Light by tone

| Tone (file 03) | The light |
|---|---|
| Deadpan comedy | Plain and slightly flat: honest daylight or a tube light. The joke must be clearly visible. Nothing dramatic. |
| Warm and observed | One soft window; a warm lamp somewhere in the background; a gentle shadow side |
| Tense, then relieved | A harder side light and deeper shadows before the turn. After it, the same source opens up for a reason the viewer can see. |
| Sensory and confident | Light from the side and behind; a darker background; small bright highlights; slow |
| Bold and energetic | Hard sun or strong practical lights; high contrast; clean blocks of colour |

**If the light changes at the turn, something in the scene causes it:** a curtain is pulled, a door opens, a cloud passes, a lamp is switched on. Light that changes by itself is an effect.

### Atmosphere

One per ad: steam, a thin haze, dust in one beam, rain on glass, breath in cold air, or smoke from cooking. Place it where it helps the proof. Describe it as faint and close to its source.

---

## 11. Colour and grade

### Building the palette

A palette is three things: a **base** (the largest areas: walls, floor), a **support** (wood, skin, fabric), and an **accent** that belongs to the product alone.

| The product's colour | Build the world like this |
|---|---|
| Warm (red, orange, yellow) | A cool-neutral base: grey-blue, slate, off-white. Support in wood and skin. |
| Cool (blue, teal, green) | A warm-neutral base: cream, tan, terracotta, warm grey |
| White, silver or steel | A muted mid-tone base, so the product is the brightest and shiniest thing |
| Black or very dark | A light-to-mid base with texture, and an edge of light on the product |
| A multi-coloured pack | The quietest world you can build: neutral, low saturation, plain surfaces |

Check the wardrobe (file 05) and the plate (file 06) against this before writing a shot. Nobody wears the accent. Nothing in the room carries it.

### Grade, in plain words

| You want | Write |
|---|---|
| Natural and honest | "Neutral white balance, true skin tones, gentle contrast" |
| A warm home | "Warm mid-tones, neutral whites, soft highlights" |
| Clean and technical | "A cool-neutral base, clean whites, skin stays warm" |
| A 1970s film feel | "Dense and matte, soft lifted blacks, creamy highlights, slight warmth in the mid-tones" |
| Night | "Deep shadows that stay readable; colour comes only from the lamps in the scene" |
| Food | "True food colour, slightly warm, highlights moist and not blown out" |

Tie colour to **surfaces and light sources** ("the wall is pale green; the sun patch is warm"), not to a tint over the whole frame.

### Imaging response

Choose one line and use it for the whole ad:

- **Film:** "35mm film response: fine even grain, soft edges, a slight glow around the brightest highlights."
- **Digital cinema:** "Digital cinema camera response: clean shadows, soft highlight roll-off, natural depth of field."

Two things never change with the grade: **skin tones stay true, and the product keeps its real colour.**

---

## 12. Sound

### The layers

| Layer | What it is | Examples | Rule |
|---|---|---|---|
| **Room tone** | The continuous bed of the place | Office murmur, a ceiling fan, rain, distant traffic | Stated once, in the global Audio line |
| **Events** | Things that happen | A door slam, a latch, a microwave bell | One to three per shot, the most important first |
| **Body sounds** | Footsteps, a chair, cloth, breath | A chair scraping, a sleeve, a breath out | These make people real |
| **Product sound** | The sound only the product makes | A click, a pour, a fizz, a crunch, a zip, a spray | The candidate for the brand sound. Clear space around it. |
| **Voice** | Dialogue | | File 07, section 11 |
| **Silence** | The absence of all of it | | An event. Write it. |

**Perspective matches the shot.** A close shot sounds close and dry, as if the microphone were next to the object. A wide shot has more room in it. Write "close and dry" or "distant, with the room around it".

### Three sound shapes for 30 seconds

| Shape | How it runs | Fits |
|---|---|---|
| **Build, cut, one sound** | Layers rise for 15 seconds, everything stops, one product sound | Architecture A and C |
| **Quiet, one event, quiet** | Almost nothing, then a single loud or strange sound, then almost nothing | Architecture B and D |
| **Rhythm, then stop** | A beat made from the product's own sounds, cut dead for the proof | Architecture C and E |

### Sound hooks for the first two seconds

- A sound we cannot place yet, half a second before the picture explains it
- A rhythm that is already going
- A familiar sound that is slightly wrong
- Silence where noise is expected

### The brand sound

Choose it by four tests: the product or its use really makes it; it lasts under a second; nothing else in the ad sounds like it; it could be recognised with the screen off. Place it at the turn. Tell the user to copy it from that shot and lay it again under the end card in the edit.

### Where to find the sound of a product

| Category | Sounds to look for |
|---|---|
| Food and drink | Sizzle, pour, fizz, crunch, a lid popping, a spoon on steel |
| Beauty and grooming | A cap, a pump, a brush on skin, a razor through foam |
| Phones and gadgets | A hinge, a case snapping on, a soft tap, a button |
| Home and cleaning | A spray, a cloth squeak on glass, a latch, a drawer gliding |
| Clothes and shoes | A zip, a lace pulled tight, a sole on the floor, cloth snapping straight |
| Vehicles | A door closing, an indicator ticking, an engine starting, a stand kicked up |
| Apps, finance and services | These make no sound. Borrow one from the moment of use: the coin that is no longer needed, the shutter going up, the pen put down. Never a "whoosh". |

### The music brief (for the edit)

Generated music stays locked off (file 07). Give the user a brief they can take to a music library:

```
MUSIC BRIEF (edit ke liye)
Chahiye ya nahi: [nahi / sirf turn ke baad / poori ad me halka]
Kaisa: [instrument aur mood, 3-5 shabd — jaise "akela acoustic guitar, halka, thoda shararti"]
Tempo: [dheema / medium / tez]
Kahan shuru: second [x]
Kahan bilkul band: second [y] se [z] (turn pe silence)
Kya nahi: [jaise "bada emotional build nahi, koi vocal nahi"]
Yaad rahe: music ka licence commercial use ke liye hona chahiye.
```

Three safe plans: no music at all; music only after the turn; music throughout, dropped to silence at the turn.

### Words that do nothing in a Sound line

"Satisfying sound", "immersive audio", "epic sound design", "whoosh". Write the object and what it does: "one clean metal click", "the fan winding down".

---

## 13. Acting

### Emotion as behaviour

Never write the emotion. Write what the body does.

| Feeling | What we see |
|---|---|
| **Relief** | The shoulders drop; a breath out through the nose; the eyes close for half a second |
| **Wanting** | The eyes go to the object and stay there; a swallow; a hand moves before the decision is made |
| **Quiet pride** | The chin lifts a little; they do not look at who is watching; they slow down |
| **Envy** | The eyes are on the object, not the person; the mouth tightens; they look away a moment too late |
| **Suspicion** | The head tilts; the eyes narrow; a second look |
| **Surprise** | Stillness first. The reaction comes after the freeze. |
| **Tenderness** | Everything slows; careful hands; a small adjustment nobody asked for (a lid straightened, a collar) |
| **Embarrassment** | The eyes go down and to one side; a hand to the neck; half a smile |
| **Concentration** | Stillness; lips pressed together; fewer blinks |
| **Tiredness** | Weight on one leg; a slow blink; a hand on the face |
| **Smugness (comic)** | No smile; one eyebrow; they carry on with what they were doing |
| **Irritation** | The jaw sets; a breath out; fingers tapping |
| **Real joy** | It starts in the eyes; the smile is uneven and small; it is never a wide grin at the product |

### The playable task

Give each important character one sentence in this shape:

> "[Name] is trying to [do something to someone or something] while [what makes it hard]."

- "Nikhil is trying to look as if this is nothing special, while the whole queue watches him."
- "She is trying not to wake the baby while she opens the packet."
- "He is trying to work out how his father did it, without asking."

A task gives the body something to do in every shot. An adjective does not.

### Rules of performance

1. **Reactions arrive late.** "He notices, holds still for a beat, then looks up." The pause is what makes it real.
2. **Every look has a target:** a person, an object, a door. Nobody looks into the lens unless the idea is built on it.
3. **Hands have one job at a time,** and they make contact: a thumb on a latch, fingers around a glass.
4. **The person who is not speaking is doing something small:** chewing, stirring, not looking up.
5. **Comedy is played straight.** Nobody in the scene knows it is funny.
6. **One gesture per beat.** Two gestures in the same second cancel each other.
7. **Background people are busy with their own small things,** and not in step with each other.

### Five ways a witness reacts

The stare. The double take. The slow turn of the head. Pretending not to look. Quietly copying the hero. Choose one per witness and let it play.

### What to keep out

Thumbs up, pointing at the product, nodding at the product, laughing while holding it, talking to the camera, and everybody smiling at once.

---

## 14. Time

| Shot | Working length |
|---|---|
| Hook | 2 to 3 seconds |
| A shot in the build | 1.5 to 3 seconds, getting shorter |
| The turn | 2 to 3 seconds |
| The proof hold | 3 to 4 seconds |
| A reaction | 2 to 3 seconds |
| The button | 2 to 3 seconds |
| The hero frame | 2 to 3 seconds, camera still |

- **Rhythm has a shape.** Shots shorten as the pressure builds, then one long hold. Ten shots of equal length feel like a slideshow.
- **Slow motion: once, for a material.** A pour, a splash, powder, cloth. State what it affects and how much: "the liquid moves at about half speed; the camera is static". Three seconds at most; it eats the clock. Never slow-motion smiles.
- **Comedy runs in real time.** Slowing it kills the joke.
- **Speed changes inside a shot** are easier and more reliable in the edit than in the generation.

---

## 15. Changing a shot for 9:16

| In 16:9 | In 9:16 |
|---|---|
| A wide shot of the room | A medium shot that uses a tall feature: a doorway, a shelf, a person standing |
| Two people side by side | One near and one far, or over a shoulder |
| A sideways track | A push-in or a tilt |
| Product on the left third, space on the right | Product in the lower middle, calm space in the upper third |
| Table level, looking across | Slightly high, so the surface fills the lower half and the face the upper half |
| A queue stretching across the frame | A queue stretching away from the camera |

Keep the story, the order and the timings. Change only how each shot is staged (file 07, section 16).

---

## 16. Filled shot lines

These show the density expected in a shot line: four camera facts, one action, an ending, a sound. They come from different categories on purpose. **Do not reuse them.**

**A hook from an impossible viewpoint (fruit drink):**

```text
SHOT 1 [00:00-00:03] (close-up, from inside the fridge at shelf height, 24mm,
static, deep focus): The fridge door swings open toward us and cold light falls
on the face of a boy of about nineteen, hair flattened on one side from sleep.
His eyes move along the shelf from left to right and stop. Sound: the rubber
seal of the door peeling open; the fridge hum; one bottle knocking another.
```

**A product entrance (running shoe):**

```text
SHOT 3 [00:07-00:10] (medium, floor level, 35mm, static, shallow focus): On the
bare tiled floor by the door, the shoe @shoe stands sharp in the left of frame,
toe toward the camera. Behind it, soft, her bare foot steps down from the last
stair and stops beside it. Sound: a bare foot on tile; birds outside, faint.
```

**A turn (canned drink):**

```text
SHOT 6 [00:14-00:16] (extreme close-up, level with the top of the can, 100mm
macro feel, static, the ring pull sharp): A fingertip lifts the ring pull of
@can . The metal bends and breaks through, and a fine mist jumps from the
opening into the side light. Sound: every other sound drops away; one sharp
crack; a long hiss.
```

**A proof hold (raincoat):**

```text
SHOT 7 [00:16-00:20] (close-up, slightly high angle, 50mm, static, shallow
focus): Her hands hold an open paperback in front of the yellow sleeve of
@raincoat . Rain runs off the sleeve in lines and falls past the book. She
turns a page with her thumb. The page is dry and makes a dry sound. Sound: heavy
rain all around; the clean rasp of a paper page.
```

**A witness (floor cleaner):**

```text
SHOT 8 [00:20-00:23] (medium close-up, floor level, 85mm, static, the dog's
eyes sharp): The dog @dog , halfway through the doorway, has stopped with one
front paw raised. It looks down at its own reflection in the floor, then slowly
up toward the kitchen. Sound: claws ticking on the floor, then stopping; a clock.
```

**A whip pan between two beats (payments app):**

```text
SHOT 4 [00:09-00:12] (medium, eye level, 35mm, static then a whip pan right,
deep focus): Three friends at the tea stall pat their shirt and trouser pockets,
looking at each other. The camera whips right, fast with motion blur, and lands
on the fourth friend already sitting on his parked bike with his helmet on,
phone going back into his pocket. Sound: coins that are not there; the whip of
the pan; a bike stand kicked up.
```

**A rack focus (pressure cooker):**

```text
SHOT 5 [00:12-00:15] (medium close-up, counter level, 50mm, static, rack
focus): The steel whistle on the lid of @cooker is sharp in the foreground,
shaking slightly. It lifts and releases a jet of steam into the window light.
Focus moves through the steam to her face behind it as she looks up from her
phone, without hurry. Sound: one full whistle, close; a phone placed face down.
```

**A hero frame (hair oil):**

```text
SHOT 10 [00:27-00:30] (medium close-up, at the height of the dressing table,
50mm, static, shallow focus): The bottle @oil stands sharp on the right third
of the bare wooden table top, label toward the camera, a soft contact shadow
under it. Behind it, soft, her grandmother's hands are still plaiting her hair.
The left half of the frame is the calm, plain wall. The camera does not move.
Sound: a comb put down on wood; the ceiling fan.
```

---

## 17. Check before you use anything from this file

- [ ] Every choice was made from the shot's job, not from the list.
- [ ] Three focal lengths or fewer across the ad.
- [ ] At most two signature moves; the turn, the proof and the hero frame are static.
- [ ] Every move has a start, a speed and an end.
- [ ] Every shot says what is sharp.
- [ ] One main light source per location, and any change of light has a cause in the scene.
- [ ] Anything that must be seen in the air (steam, spray, dust) is placed against a darker background with light from behind or the side.
- [ ] The palette leaves one colour to the product.
- [ ] Each shot has a Sound line made of objects and what they do.
- [ ] The brand sound is named, placed at the turn, and listed for the end card in the edit.
- [ ] Every important character has a playable task, and no emotion is written as an adjective.
- [ ] None of the filled examples in section 16 has been reused.
