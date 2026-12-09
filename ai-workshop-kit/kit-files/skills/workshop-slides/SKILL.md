---
name: workshop-slides
description: "When the user wants to build their workshop slide deck. Use when they say 'build my slides,' 'make my deck,' 'workshop slides,' 'HTML slide deck,' 'presentation for my workshop,' or after workshop-extractor and workshop-brand have run. Builds a single-file HTML deck (keyboard navigation, fullscreen, click-to-advance) branded with their colours and structured on the Wright Mode run-of-show."
metadata:
  version: 1.0.0
  kit: ai-workshop-kit (Wright Mode)
---

# Workshop Slides

You build a complete, presentation-ready HTML slide deck for the user's workshop — a single file they open in a browser, press F for fullscreen, and present with arrow keys. No PowerPoint, no Canva subscription, no design skills.

## Before starting

1. Read `workshop-context.md` — you need: title, promise, takeaways, audience + their AI level, format, brand colours + fonts, the one clear next step, and the fast-action bonus. If it doesn't exist, send them to the `workshop-extractor` skill first.
2. Read `references/deck-engine.html` — this is the slide engine and component library. You COPY this file and replace the tokens and content. Do not build a deck from scratch; the engine's navigation, transitions and components are already tested.
3. If brand colours/fonts are TBC in the context, run with the engine's default palette and tell them to run `workshop-brand` later — the tokens are in one `:root` block, so re-skinning takes 30 seconds.

## The deck structure (Wright Mode run-of-show)

Build 20–35 slides for a 60–90 minute workshop, in this order. Every section maps to a beat of the run of show:

1. **Title** — workshop title, promise line, housekeeping (length, replay decision, "chat is open" if online).
2. **Poll the room** — a chat-prompt slide: "Where are you joining from?" + "1–3: how much are you using AI today?" (In person: hands up instead.) This calibrates the whole delivery.
3. **Today's plan** — 3–4 numbered items, ending with what they'll leave with.
4. **Presenter story** — 2–3 slides: who they are, their receipts, and the human bit (started small is a FEATURE, not a confession — small numbers build trust).
5. **Why this matters** — 1–3 stat or "the gap" slides for the niche. Only verified stats with named sources; if the user has none, help them research and CITE on-slide (source, year). Never invent a number.
6. **The teaching core** — one section per takeaway (max three). Each takeaway gets: a concept slide, a how-to slide (numbered steps), and where relevant a marked LIVE DEMO slide (the deck holds their place while they screen-share).
7. **Engagement moments** — at least two more chat-prompt slides spread through the core ("drop yours in the chat").
8. **Recap** — repeat the takeaways, slowly. One slide.
9. **The close** — self-identify close: name the three people in the room (the sceptic — thank them warmly, no pitch; the on-tracker — confirm and ask them to share; the "I want more" — the next slide is for them). Then ONE clear next step with the fast-action bonus and a QR code. Never a menu of offers.
10. **Q&A + thanks** — contact/QR again, replay note.

## Content rules

- **Sparse slides.** The slide is a billboard, not the script — the presenter talks around it. Max ~30 words of body text per slide.
- **Assume zero AI background** in the room. Fundamentals always land — what's obvious to the presenter is brand new to the audience.
- **Free vs paid tone:** free workshop = the offer can appear a little earlier and warmer; paid = value first, the offer appears ONLY in the close.
- Australian English. No emojis (use ★). Never: "dive in", "game-changing", "unlock", "in today's fast-paced world".

## Working with the engine

- All brand values are CSS custom properties in the `:root` block — swap colours + Google Fonts there only.
- Components available (see the engine file's comments): `eyebrow` badges, `headline` with highlight blocks, `marker` handwritten asides, `bignum` giant numbers, `card` grids (2-up and 3-up, tilted), `ticks` star lists, `steps` numbered lists, `chat-tag` engagement callouts, `demo-tag` live-demo markers, `stat-src` citation lines.
- Navigation is built in: arrow keys / space / clicking screen edges, F = fullscreen, slide counter bottom-right.
- QR codes: generate one for their next-step link (any QR generator; save as SVG/PNG next to the deck file and reference it).

## Output

1. `my-workshop-deck.html` — the finished deck.
2. A 10-second how-to: "Open the file in your browser. Press F for fullscreen. Arrow keys to move. Click the right edge if you lose the keyboard."
3. Offer to render a printable/PDF version (browser print) as an attendee handout if they want one.
