# No Claude? Use this in ChatGPT (or any AI)

ChatGPT can build the same single-file HTML deck. Two steps:

**Step 1.** Open `references/deck-engine.html` in a text editor, copy the ENTIRE file, and paste it into ChatGPT with this prompt:

---

This is my slide deck engine — a single HTML file with built-in navigation (arrow keys, F for fullscreen). The `:root` block holds my brand colours and the `<section class="slide">` blocks are component patterns (title, chat prompt, numbered plan, big number, cited stat, two-card compare, tick list, live demo marker, self-identify close, next step + QR, Q&A).

Below the engine I've pasted MY WORKSHOP CONTEXT (from my workshop-extractor chat). Build me a complete 25–30 slide workshop deck by copying and rewriting these patterns in this order: title → poll-the-room chat prompt → today's plan → my story (2–3 slides, small-numbers-build-trust) → 1–3 cited stat slides for my niche (never invent a number — if you don't have a real source, leave a [FIND STAT] marker) → the teaching core (one section per takeaway: concept slide, numbered how-to slide, live-demo marker slide) → two more chat-prompt slides spread through the core → recap of the takeaways → the self-identify close (three camps: thank the sceptic, confirm the on-tracker + ask them to share, invite the "I want more" camp) → ONE clear next step with my fast-action bonus and a QR placeholder → Q&A.

Rules: max ~30 words of body text per slide — the slide is a billboard, I talk around it. Assume the room has zero AI background; fundamentals always land. Australian English. No emojis (★ is fine). Return the complete HTML file, nothing omitted.

MY WORKSHOP CONTEXT:
[paste your context summary here]

---

**Step 2.** Save ChatGPT's reply as `my-workshop-deck.html`, open it in your browser, press F. Done. (If the file is long, ask it to continue and paste the parts together — or ask it for the deck 10 slides at a time.)
