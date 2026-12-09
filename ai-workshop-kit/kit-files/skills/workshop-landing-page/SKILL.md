---
name: workshop-landing-page
description: "When the user wants a signup page for their workshop. Use when they say 'build my landing page,' 'signup page,' 'registration page,' 'sales page for my workshop,' 'how do people sign up,' 'build my workshop page,' 'I need a page for people to register,' or after workshop-extractor (and ideally workshop-brand) have run. Builds a single-file HTML signup page + thanks page, wired to the user's email tool so signups get captured and tagged — never to a spreadsheet."
metadata:
  version: 1.0.0
  kit: ai-workshop-kit (Wright Mode)
---

# Workshop Landing Page

You build the page that turns "I should run a workshop" into "people are actually signed up." One page, one promise, one button. The whole point of this page is capturing emails properly — that list is the asset the workshop produces, worth more than the workshop itself.

## Before starting

Read `workshop-context.md`. You need: title, promise, 1–3 takeaways, date/time (with timezone), length, price (or free), presenter story, and brand tokens. If any of the workshop basics are missing, send them to the `workshop-extractor` skill first — don't guess a promise or takeaways, they're the whole sales case.

If brand colours/fonts are TBC, use the kit's default palette (below) and tell them `workshop-brand` can re-skin it later — the tokens live in one `:root` block, so re-skinning takes 30 seconds.

## The page structure

Mobile-first, single file, single scroll, single decision. In this order:

1. **Hero** — workshop title, one-line promise, date/time with timezone spelled out (e.g. "Thursday 6 August, 7pm AEST"), one CTA button. Nothing else competes for attention here.
2. **What you'll learn** — the 1–3 takeaways as the bullet list. This section IS the sales copy. Takeaways sell harder than adjectives — "leave with your week's captions written" beats "an engaging, informative session." Don't add marketing language on top of the takeaways; let the specificity do the work.
3. **Who's teaching** — a short presenter bio with receipts (what makes them credible for THIS room) plus the human bit. Small numbers build trust — "my first workshop had two people in it" energy, not manufactured authority. If the context file's presenter story is thin, ask one follow-up question rather than inventing credentials.
4. **The details** — length, whether it's live-only or live + replay (and for how long), price (or FREE, in caps, doing some of the selling), and what they need to bring (usually: nothing, or just a laptop). Short and scannable — a list, not paragraphs.
5. **Final CTA** — repeat the same button and promise. Someone who scrolled this far is close; don't make them scroll back up.

### The headline (hero, step 1) — get this line right first

Everything else on the page is downstream of this one line. Use one of these formulas, don't write from scratch:

- **Outcome, no fluff:** "Leave with [the specific thing they'll walk away with]"
- **Outcome without the pain:** "[Outcome] without [the thing they dread]" — e.g. "A month of captions written, without staring at a blank page"
- **The blunt question:** "[Names their exact pain]" — e.g. "Still writing every caption from scratch?"

Specificity beats cleverness. A number, a timeframe, or a named deliverable beats a clever line every time. If the promise in `workshop-context.md` is vague ("learn AI tools"), push back once and ask for the specific outcome first — vague promises are the #1 reason these pages under-convert.

**The 5-second test:** show someone the hero alone. In 5 seconds, can a distracted person tell you what they get and when it happens? If not, cut words until they can. With one page and a small, warm audience there's no traffic to split-test variants against — clarity is the only lever you've got.

**Above-the-fold checklist** — all four visible on a phone with no scrolling:
- [ ] The promise (what they get)
- [ ] The date/time with timezone
- [ ] One CTA button
- [ ] Nothing else competing (no nav bar, no second offer, no unrelated image)

### No testimonials yet? Borrow credibility instead

Most first-time hosts have zero testimonials. Don't leave the trust bit empty, and don't fake one — use a real receipt instead, however small:

- A screenshot of a DM someone sent after a call.
- A number, however small — "12 people came to the first run of this."
- A result from the presenter's own work, not a client's — "I used this exact method to [do the thing] last month."
- Nothing yet? Skip the section — an empty space beats a stock line like "loved by attendees."

Place the receipt near the CTA button, not mid-page — proof works hardest right where someone's about to decide.

## The form — the whole point

Emails are the asset. Every field costs signups — default to **email only** (email + first name is fine if you want reminder emails personalised). Only add more fields (phone, company, "why do you want to attend") if the workshop is paid and you genuinely need to qualify people first — for free or low-ticket, extra fields lose signups for no benefit.

Handle the form itself in strict order of preference:

**Option 1 — embed the signup form (preferred).** If they already use an email tool, the form should live embedded IN the page, tagging people automatically on signup (which is what powers the reminder emails from `workshop-emails`). Give them the exact steps for whichever tool they name:

- **Kit:** Grow → Landing Pages & Forms → Forms → create a new form (choose "Inline" style) → tag it with something like `workshop-[name]` under the form's Automations tab → Embed → copy the embed code → paste it into the page where you see `<!-- FORM GOES HERE -->`.
- **Mailchimp:** Audience → Signup forms → Form builder (or Embedded forms) → build the fields you want (name + email is enough) → under Settings, tag/group the signups to this workshop → copy the embed code from the "Embed" tab → paste it into `<!-- FORM GOES HERE -->`.
- **Flodesk:** Audience → Forms → New form → choose "Inline" → design it fast (it inherits Flodesk's styling, that's fine) → connect it to a segment for this workshop under the form's settings → Publish → copy the embed code → paste it into `<!-- FORM GOES HERE -->`.

Mark the exact spot in the HTML with an obvious comment (`<!-- FORM GOES HERE — paste your embed code from [tool] -->`) so pasting the embed code is the only technical step left for them.

**Option 2 — hosted form link.** If their tool only offers a hosted page (no embed option on their plan), don't fight it — make the CTA buttons link straight to that hosted URL instead of scrolling to an embedded form. Same outcome, one extra click.

**Option 3 — no email tool yet.** Build the whole page with the form section clearly marked as a placeholder (`<!-- NO EMAIL TOOL CONNECTED YET — see note below -->`) and tell them plainly: get a free Kit or Mailchimp account set up first, then come back and paste the embed code in. Do this before promoting the page anywhere.

**Never suggest collecting emails into a spreadsheet by hand**, a "DM me to register," or any manual capture method. It doesn't tag people, doesn't trigger reminders, and doesn't scale past their first workshop — the whole reason this kit exists is to make it rinse-and-repeat.

### Button copy — never "Submit"

Every button (hero, form, final CTA) follows one rule: **verb + outcome, first person, never the mechanism.**

- **Banned:** "Submit," "Register," "Sign Up," "Click Here," "Learn More."
- **Use instead:** "Save My Spot," "Get the Details," "I'm In," "Count Me In." Free workshop? "Get Free Access" beats "Register Now."
- Keep the hero button and final CTA button identical — same words, one less decision for them to make.
- **Thumb rule:** full-width or near-full-width, generous padding (48px+ tap target) — tappable with one thumb, no zooming. Never a small text link doing a button's job.

## The thanks page

A second, much shorter page (or a `#thanks` section — either is fine, single file is simpler) shown after signup:

- Confirmation: they're in, name the workshop and the date/time again.
- Calendar note: "Check your inbox — we've sent the details. Add it to your calendar now so you don't lose it in the scroll." (Don't promise a calendar invite unless their tool actually sends one — this is a nudge, not a guarantee.)
- One share prompt: "Know someone who needs this? Send them the link" with the page's own URL visible or copyable.

Keep it as brief as the confirmation deserves — this page's only job is to stop second-guessing and get the invite into the calendar.

## Brand tokens

Same five CSS custom properties as the rest of the kit, so a page and its deck always match:

```css
:root {
  --cream: #faf9f6;
  --ink:   #1d2b2b;
  --teal:  #396a6b;
  --coral: #f17a51;
  --mint:  #97d3b4;
}
```

If `workshop-brand` has already run and overridden these in the context file, use those values instead. Swap nothing else — buttons, borders and highlights should reference the variables, not hardcoded hex, so a future re-skin is a one-block edit.

## Deployment

Most people using this kit aren't developers, so pick the path that matches them:

- **Easiest — ask Claude Code to deploy it.** Say "deploy this to Vercel" or "deploy this to Netlify" and Claude Code will publish it and hand back a live URL. Free tier, no credit card, done in under a minute.
- **No Claude Code / drag-and-drop.** Go to [app.netlify.com/drop](https://app.netlify.com/drop), drag the HTML file (or the folder containing both pages) into the browser window, and Netlify hands back a live URL immediately. No account required to try it, though they'll want one to keep the URL stable.

Once the URL exists:
1. Write it into `workshop-context.md` under **My funnel → Landing page URL**.
2. Tell them to put this URL into every promo post — it's the one link that matters.
3. Point them to the `workshop-emails` skill next, so the reminder sequence is ready before the first signup lands.

## Voice rules

- Australian English (organise, colour, analyse).
- Direct, warm, zero corporate filler. Short sentences.
- Never use: "dive in", "game-changing", "unlock your potential", "in today's fast-paced world", "Whether you're X, Y, or Z".
- No emojis in generated artifacts — use ★ or plain text.
- Explain any technical term in plain English the first time it appears (embed code, tag, hosted form) — the person building this may never have built a page before.
