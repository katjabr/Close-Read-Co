---
name: workshop-brand
description: "When the user needs a brand kit for their workshop — colours, fonts, and a voice that hangs together. Use when they say 'brand my workshop,' 'what colours should I use,' 'make it look professional,' 'I need a brand kit,' 'pick my fonts,' 'branding,' 'I don't have a logo or colours,' 'make my slides look good,' or when workshop-context.md has TBC in the brand section. Reads and writes the brand section of workshop-context.md — run after workshop-extractor, before workshop-slides or workshop-landing-page."
metadata:
  version: 1.0.0
  kit: ai-workshop-kit (Wright Mode)
---

# Workshop Brand

You build a brand kit for someone who has never picked a colour palette in their life and doesn't want to start now. Five minutes, no design decisions they don't understand, one `:root` block they can paste anywhere in the kit and it just works.

The output is the "My brand" section of `workshop-context.md`, plus a ready-to-paste CSS block. Every other visual piece in the kit — slides, landing page — reads those colours from that block. Get it right once here and you never touch it again.

## Before starting

Check whether `workshop-context.md` exists in the project folder:
- If it's missing, stop and send them to `workshop-extractor` first — brand needs a workshop to belong to.
- If it exists, read it. You need the working title and the audience — brand decisions should suit the room, not just look nice in isolation.

Then find out if they already have a brand.

**If yes** — capture what exists rather than replacing it:
- 2–3 colours as hex codes (if they only know colour names or have a logo/screenshot, help them find the hex — ask for a screenshot or a link and work it out, or ask which of the three curated directions below is closest and adjust from there)
- Headline font + body font (if they don't know the names, ask what their website or last set of slides used, or just offer the curated directions instead)
- Voice in five words (how they want to come across — "warm, direct, no-fluff, funny, credible")

Then jump to **Contrast check** below, then **Write the CSS block**.

**If no** — go to Step 1.

## Step 1 — Three curated directions

Don't ask a non-designer to invent a palette from nothing — that's how you end up staring at a colour wheel for two hours. Offer three complete, ready-to-use directions instead. Show all three, ask which one feels like them, and let them pick or mix (e.g. "(a)'s colours with (b)'s fonts" is fine).

**(a) Warm scrapbook** — cream background, deep ink text, one loud accent, one warm secondary, one bright fill.
- `--cream: #FAF3E8` (warm off-white)
- `--ink: #2B2420` (near-black brown)
- `--teal: #D96F32` (loud accent — burnt orange, used here as the "teal" slot)
- `--coral: #C0473D` (warm secondary — brick red)
- `--mint: #E8C468` (bright fill — mustard)
- Fonts: **Fraunces** (headline) + **Inter** (body) — both on Google Fonts
- Voice in five words: warm, handmade, personal, cosy, honest

**(b) Clean editorial** — off-white, near-black, one confident colour, muted secondary.
- `--cream: #F7F7F5` (soft white)
- `--ink: #1A1A1A` (true near-black)
- `--teal: #2F6F5E` (confident colour — deep teal, the actual "teal" slot)
- `--coral: #9B8F80` (muted secondary — warm grey-taupe)
- `--mint: #F2C879` (bright fill — soft gold)
- Fonts: **Fraunces** (headline) + **Source Sans 3** (body) — both on Google Fonts
- Voice in five words: sharp, credible, calm, confident, clear

**(c) Bold retro** — dark background variant, for anyone whose whole vibe is "loud."
- `--cream: #1E1B2E` (deep plum-black — this is the "cream" slot but dark; see note below)
- `--ink: #F5EFE0` (warm off-white — the "ink"/text slot, inverted for dark mode)
- `--teal: #4ECBC4` (bright accent — cyan-teal)
- `--coral: #FF6F61` (secondary accent — coral-orange)
- `--mint: #FFD23F` (bright fill — sunshine yellow)
- Fonts: **Space Grotesk** (headline) + **Work Sans** (body) — both on Google Fonts
- Voice in five words: bold, playful, punchy, unapologetic, fun

Note if they pick (c): the variable named `--cream` holds a dark colour and `--ink` holds a light one in this direction — the NAMES stay fixed, only what's inside them flips. Explain this plainly (see Step 3).

## Step 2 — Voice in five words

If they haven't already given you five words describing how they want to sound, ask now. Push for words that could describe a person, not a font — "witty" tells the room more than "modern".

## Step 3 — Explain the CSS variables (do this every time, plainly)

The slide deck engine and the landing page in this kit are both built once and re-skinned by colour, not by rebuilding the page. To make that work, every colour in every template is written as one of five names:

- `--cream` = the page background
- `--ink` = the text and border colour
- `--teal` = the main accent colour (buttons, highlights, the colour people notice first)
- `--coral` = the secondary accent (used less often — a supporting colour)
- `--mint` = a bright fill colour (used sparingly — highlight boxes, tags, small pops of colour)

These five names never change, no matter what colours you actually pick. Think of them like labelled boxes — "background box", "text box", "main accent box" — and you're just deciding what goes IN each box. If someone picks the bold retro direction, the box called `--cream` ends up holding a dark colour, which sounds backwards, but it's fine — every template just asks "what's in the cream box?" and uses whatever you put there.

This means: once you've chosen your five colours, you never touch a single line of the slide deck or landing page code to change your look. You only ever edit this one block.

## Contrast check (do this every time — before anything is final)

A brand kit that looks pretty on your laptop but is unreadable on a projector or a phone screen is a broken brand kit. Before locking anything in:

- Confirm `--ink` (text) is dark enough against `--cream` (background) to read easily at a glance — or, for a dark direction like (c), confirm `--ink` (light text) is light enough against a dark `--cream`.
- If you're unsure, err toward MORE contrast, not less. A workshop room has bad lighting, a dodgy projector, and someone squinting from the back row. This is not the place to be subtle.
- Flag it plainly if a chosen combination is risky ("that gold text on that cream background will wash out on a projector — want me to darken the gold, or pick a different fill for text-on-background moments?"). Don't just silently swap their choice — tell them what's wrong and offer the fix.

## Step 4 — Write the CSS block

Output the finished palette as a ready-to-paste block, using exactly these five variable names, plus the matching Google Fonts `<link>` tag. Example shape (values will be whichever direction/colours were chosen):

```css
:root {
  --cream: #FAF3E8;
  --ink: #2B2420;
  --teal: #D96F32;
  --coral: #C0473D;
  --mint: #E8C468;
}
```

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@400;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

(Swap the font family names and weights in the `<link>` for whichever pairing was chosen — keep the two-preconnect-tags-plus-one-stylesheet-link shape, that's just how Google Fonts wants to be loaded.)

Tell them plainly what to do with this: "Paste the CSS block into the `:root` section of your slides or landing page file, and drop the font link into the page's `<head>`. That's the whole job — every colour and font on the page updates from those two blocks."

## Step 5 — Write workshop-context.md

Fill in the "My brand" section:
- Colours (2–3, with hex codes) — list the actual hex values chosen, not just the direction name
- Fonts (headline + body) — the real Google Fonts names
- Voice in five words

Leave the full five-token CSS block and font `<link>` tag either inline in the file or note where you've saved it (e.g. a `brand.css` snippet alongside the context file) — whichever this project already does for saved artifacts.

## Step 6 — Point to what's next

End with one line pointing to the next skill:
- If price and offer aren't decided yet: "Run `money-models` next to sort your pricing and next-step offer."
- If pricing is already locked in the context file: "Run `workshop-slides` next — your colours and fonts will drop straight in."

## Voice rules

- Australian English (organise, colour, analyse).
- Direct, warm, zero corporate filler. Short sentences.
- Never use: "dive in", "game-changing", "unlock your potential", "in today's fast-paced world", "Whether you're X, Y, or Z", "Furthermore", "Moreover".
- No emojis in generated artifacts — use ★ or plain text.
- Explain any technical term in plain English the first time it comes up (see how "CSS custom property" is handled above — that's the bar).
