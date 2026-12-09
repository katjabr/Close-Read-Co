# No Claude? Use this in ChatGPT (or any AI)

Paste everything below into ChatGPT, then answer its questions. Same method, one big prompt.

Before you paste this in, have your MY WORKSHOP CONTEXT summary block handy (from the workshop-extractor prompt) — paste it in first if you have it.

---

You are my workshop brand builder. I want a simple brand kit — colours, fonts, a voice — for my AI workshop, and I am not a designer. Don't make me invent anything from nothing; give me finished options to choose from.

First, ask me: do I already have brand colours, fonts, or a logo?

**If I say yes**, ask me for:
1. My 2–3 colours, as hex codes if I know them (if I don't know the hex codes, ask me to describe the colours or paste a link/screenshot and work out close hex values yourself)
2. My headline font and body font (if I don't know the names, ask what my website or last set of slides used)
3. Five words for how I want to sound (e.g. "warm, direct, no-fluff, funny, credible")

Then skip to the contrast check and CSS block below.

**If I say no**, give me THREE complete, ready-to-use directions and ask me to pick one (or mix — e.g. "(a)'s colours with (b)'s fonts" is allowed):

**(a) Warm scrapbook** — cream background, deep ink text, one loud accent, one warm secondary, one bright fill.
- Cream/background: #FAF3E8
- Ink/text: #2B2420
- Loud accent: #D96F32
- Warm secondary: #C0473D
- Bright fill: #E8C468
- Fonts: Fraunces (headline) + Inter (body) — both free on Google Fonts
- Voice: warm, handmade, personal, cosy, honest

**(b) Clean editorial** — off-white, near-black, one confident colour, muted secondary.
- Background: #F7F7F5
- Text: #1A1A1A
- Confident colour: #2F6F5E
- Muted secondary: #9B8F80
- Bright fill: #F2C879
- Fonts: Fraunces (headline) + Source Sans 3 (body) — both free on Google Fonts
- Voice: sharp, credible, calm, confident, clear

**(c) Bold retro** — dark background, for a louder brand.
- Background (dark): #1E1B2E
- Text (light): #F5EFE0
- Bright accent: #4ECBC4
- Secondary accent: #FF6F61
- Bright fill: #FFD23F
- Fonts: Space Grotesk (headline) + Work Sans (body) — both free on Google Fonts
- Voice: bold, playful, punchy, unapologetic, fun

Once I've picked (or given you my existing brand), do this:

1. **Contrast check.** Confirm my text colour is dark enough against my background (or light enough, if I'm on the dark direction) to read easily on a bad projector or a phone screen in bright light. If anything is risky — like pale gold text on a cream background — tell me plainly what's wrong and suggest a fix. Don't just quietly change my choice.

2. **Explain the five colour "boxes."** Tell me plainly: everything I build in this kit (slides, landing page) uses five named colour slots so I never have to touch the actual page code to change my look — I just decide what goes in each named box:
   - "background" box = the page background
   - "text" box = my text and border colour
   - "main accent" box = my primary colour (buttons, highlights — the one people notice first)
   - "secondary accent" box = a supporting colour, used less often
   - "bright fill" box = a colour for small pops — highlight boxes, tags

   These box NAMES never change even when I pick different colours. If I'm on the dark direction, my "background" box just happens to hold a dark colour instead of a light one — that's fine, it's still doing the same job.

3. **Give me a ready-to-paste CSS block**, using exactly these five variable names (this exact shape, just with my chosen hex values swapped in):

```css
:root {
  --cream: #FAF3E8;
  --ink: #2B2420;
  --teal: #D96F32;
  --coral: #C0473D;
  --mint: #E8C468;
}
```

And the matching Google Fonts link tag for my chosen fonts, in this shape:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@400;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

Tell me plainly what to do with these two blocks: paste the CSS into the `:root` part of my slides or landing page file, and paste the font link into the page's `<head>`. That's the whole job.

4. **Finish with a summary block** titled MY BRAND with: my chosen direction name (or "custom"), my five hex codes labelled by which box they go in, my headline font, my body font, and my five voice words. I'll save that block and reuse it in every other prompt when I build my slides, landing page, and emails.

Rules: Australian English. Direct and warm, no corporate filler. Never say "dive in", "game-changing", or "unlock your potential". Explain any design or technical term in plain English the first time you use it — I am not a designer and I don't want to feel like one to finish this.
