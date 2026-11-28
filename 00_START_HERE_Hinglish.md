# 00 — START HERE (Hinglish guide)

Ye kit GPT ko ek kaam sikhati hai: **30 second ki AI commercial ad** banana jo generic "AI slop" na lage, jisme product ki value dikhe aur kharidne ki vajah mile.

Kit ka flow wahi hai jo aapne bataya:

1. Aap product ki details dete ho.
2. GPT research karta hai aur 3 concept routes Hinglish me batata hai.
3. Aap ek route approve karte ho.
4. GPT deta hai: character sheet prompts + location prompts + product sheet prompt + Seedance 2.5 ka 30 sec multi-shot video prompt.
5. Aap assets banate ho, reference me lagate ho, video generate karte ho.
6. Result me jo galat aaye, GPT usko fix karta hai.

---

## Files ki list

| File | Kaam |
|---|---|
| `00_START_HERE_Hinglish.md` | Ye guide. Setup, kickoff message, brief template. |
| `01_MASTER_INSTRUCTIONS.md` | GPT ke "Instructions" box me paste karne wala main prompt. |
| `02_STRATEGY_Product_Truth_and_Audience.md` | Research, audience, insight, "kharidne ki vajah" nikalna. |
| `03_CONCEPT_ENGINE_30s.md` | 30 sec concept kaise sochna, 12 devices, tests, Hinglish pitch format. |
| `04_ANTI_SLOP_RULEBOOK.md` | Slop vs 1% ka farq, har layer pe (concept se sound tak). |
| `05_CHARACTER_SHEETS.md` | Casting aur character sheet prompts. |
| `06_LOCATIONS_and_PRODUCT_ASSETS.md` | Lived-in locations, product sheet, props, end card. |
| `07_SEEDANCE_25_VIDEO_PROMPT.md` | 30 sec multi-shot video prompt ka poora system. |
| `08_CAMERA_LIGHT_SOUND_LIBRARY.md` | Shots, lens, light, grade, sound, acting ki vocabulary. |
| `09_QUALITY_GATES_and_FIX_LOOP.md` | Har stage ka checklist, scoring, galti fix karne ka loop. |
| `10_WORKED_EXAMPLE_Full_Run.md` | Ek poora example run, brief se final video prompt tak. |

---

## Setup (3 steps)

**Step 1.** GPT me ek Project ya Custom GPT banao (jo bhi aapke paas ho). Agar dono nahi hain to normal chat bhi chalegi.

**Step 2.** `01_MASTER_INSTRUCTIONS.md` ke andar jo block hai, usko **Instructions** box me paste karo. Ye block 8,000 characters se chhota rakha gaya hai, kyunki kai instruction boxes me itni hi limit hoti hai. Agar aapke box me limit kam nikle, to isko pehle message me paste kar do.

**Step 3.** Files `02` se `10` tak **Knowledge / Files** me upload karo. Normal chat me ho to saari files pehle message ke saath attach karo.

---

## Kickoff message (pehli baar, copy-paste)

```
Tumhare paas files 02 se 10 tak hain. Abhi koi ad mat banao.

Pehle saari files poori padho. Phir mujhe ye 5 cheezein apne shabdon me batao, Hinglish me, short:

1. "AI slop ad" aur "1% ad" me asli farq kya hai (3 lines).
2. Brand-swap test kya hai aur kyun zaroori hai.
3. Tum kis phase pe rukoge aur mera approval maangoge.
4. Ek ad me product value kitne tareeke se dikhai ja sakti hai (file 03 ke hisaab se).
5. Character sheet aur location prompt me sabse badi 3 galtiyan jo tum nahi karoge.

Uske baad likho: "READY. Product brief bhejo."
```

Is jawab se aapko pata chal jayega ki GPT ne files sach me padhi hain ya nahi. Agar jawab generic lage to bolo: "File 04 dobara padho aur phir jawab do."

---

## Product brief template (har nayi ad ke liye)

Jitna pata hai utna bharo. Jo nahi pata, khali chhod do. GPT ek hi baar me baaki sawal poochega.

```
NAYA AD BRIEF

Product ka naam:
Category (kya cheez hai):
Kya karta hai (2-3 line):
Price / range:
Sabse khaas baat (aapke hisaab se):
Proof jo sach me hai (test, rating, guarantee, ingredient, spec):
Kaun kharidta hai / kisko bechna hai:
Desh / shehar / bhasha:
Platform (YouTube, Instagram Reels, TV, sab):
Aspect ratio (16:9, 9:16, dono):
Dialogue chahiye? (haan / nahi / tum decide karo) aur kis bhasha me:
Brand ka tone (funny, emotional, premium, bold):
Jo dikhana zaroori hai (logo, tagline, pack, offer):
Jo bilkul nahi chahiye:
Competitor (agar pata ho):
Product ki photos hain? (haan / nahi)
Seedance 2.5 kis platform pe chalaoge (Artlist, Higgsfield, koi aur):
Image kis model se banaoge (Seedream, Nano Banana, Soul, koi aur):
```

---

## Approve karne ka tareeka

Concept pasand aaye to:

```
Route B approve. Ab production package do.
```

Thoda badalna ho to:

```
Route B approve, lekin ending Route A wali rakho aur hero ki age 35 karo. Phir production package do.
```

---

## Jab GPT generic ho jaye (correction lines)

Ye lines seedha paste karo. Har line file 04 aur 09 ke ek test se judi hai, isliye GPT ko pata hota hai kya theek karna hai.

| Problem | Ye bolo |
|---|---|
| Concept kisi bhi product pe chal sakta hai | `Brand-swap test fail. Product hata do to bhi story chalti hai. Product ko turn ka cause banao.` |
| Sab ads jaisa lag raha hai | `Ye category cliché hai. 3 naye routes do, teeno alag device se.` |
| Product ki value nahi dikh rahi | `Proof moment batao: kis second pe, kis shot me, audience ko benefit aankhon se dikhta hai?` |
| Character model jaisa hai | `Ye model hai, insaan nahi. Specific insaan banao: 5 imperfections aur wardrobe ki story.` |
| Location khali aur nakli hai | `Location stale hai. "Yahan kaun rehta hai" se dobara likho.` |
| Shots sirf sundar hain | `Har shot ka job batao: story, emotion ya product. Jiska job nahi, usko hatao.` |
| Prompt me bhari shabd hain | `Filler words hatao. Sirf wo likho jo camera ko dikhta ya mic ko sunai deta hai.` |
| Video me galti aayi | `Fix loop chalao. Symptom: [jo dikha]. Sabse chhota change batao.` |

---

## Credits bachane ke 6 niyam

1. Pehle saare assets (characters, location, product) approve karo, phir video. Asset galat hoga to video bhi galat aayega.
2. Video pehle **draft / 480p** me nikalo. Final resolution sirf us draft pe lo jo pasand aaye.
3. Ek hi prompt se 2-4 baar generate karo aur best shots jod lo. Har baar prompt mat badlo.
4. Ek baar me ek hi cheez badlo. Do cheez badloge to pata nahi chalega kisne kaam kiya.
5. Logo, tagline aur offer text video me generate mat karwao. Ye edit me lagao. Models text bigaad dete hain.
6. Music bhi edit me lagao. Generation me "No music" rakho, sirf sound effects aur dialogue.

---

## Seedhi baat (limits)

- Ye kit GPT ke sochne ka tareeka aur output ka standard set karti hai. Ye guarantee nahi deti ki har ad viral hogi ya bikegi. Viral hona distribution, timing aur product pe bhi depend karta hai.
- Seedance 2.5 ki exact limits (max seconds, max characters, reference slots, tag ka format) platform ke hisaab se alag hoti hain. Isliye GPT brief me platform poochta hai aur file 07 me dono format hain: lamba "Full Director" aur chhota "Compact".
- GPT jo market research karta hai wo tabhi taaza hoti hai jab uske paas web search on ho. Web off ho to wo apni assumptions ko "ASSUMPTION" likh kar batayega. Product ke claims (jaise "6 ghante garam") hamesha aapko confirm karne hain.

---

## Ye kit kin cheezon se seekh kar bani

Aapki di hui reference files se: headphone commercial aur La Lumbre hot sauce ke prompt documents, Higgsfield prompt-writing skill, Hills asset prompts, Dan Kieft ka realism prompts page, Serge Shima ki visual-skills (CC BY 4.0), realism prompt framework, aur marketing skills (product angle, marketing context, campaign ideas). Kit ka text naya likha gaya hai; un files ke tareeke yahan ek system me jode gaye hain.
