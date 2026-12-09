# No Claude? Use this in ChatGPT (or any AI)

ChatGPT can build the same single-file landing page. Copy everything between the lines below into ChatGPT, then paste your workshop context (from the workshop-extractor chat, or just answer the questions inline) where marked.

---

Build me a single-file HTML landing page for my workshop. I'm not a developer — return one complete HTML file I can open directly in a browser, with all CSS inside a `<style>` tag in the `<head>`. No frameworks, no build step, no external files except Google Fonts links.

**Brand tokens** — put these in a `:root` CSS block and use `var(--name)` everywhere, never hardcoded hex, so I can re-skin it later by changing five lines:

```css
:root {
  --cream: #faf9f6;
  --ink:   #1d2b2b;
  --teal:  #396a6b;
  --coral: #f17a51;
  --mint:  #97d3b4;
}
```

(If I've given you my own brand colours below, use those five values instead of the defaults above — same variable names.)

**Page structure** — mobile-first, one long scroll, in this exact order:

1. Hero: my workshop title, one-line promise, the date/time WITH timezone spelled out in words (not just an abbreviation), and one CTA button. Nothing else in this section — no nav bar, no second offer. All four of those things must be visible on a phone screen with zero scrolling.
2. What you'll learn: my 1–3 takeaways as a bullet or tick list. Use my exact takeaways as written — don't dress them up with extra adjectives, the specificity is what sells.
3. Who's teaching: a short bio using my real credibility points, including one "small numbers" human detail (e.g. what my first workshop/client/attempt looked like) — trust reads as authenticity, not polish. If I have zero testimonials, do NOT invent one or write a generic line like "loved by attendees" — either use a real small receipt I give you (a screenshot quote, a number, a result from my own work) placed near the CTA button, or skip the section entirely.
4. The details: workshop length, live-only or live + replay (and for how long), price (or the word FREE in caps if it's free), and what attendees need to bring (usually nothing, or just a laptop). Present as a short scannable list.
5. Final CTA: repeat the hero's promise and button, word-for-word identical. Someone this far down is close to signing up — don't make them scroll back or reconsider new wording.

**The headline (hero, step 1)** — write this first, everything else follows it. Use one of these formulas: "Leave with [specific thing they'll walk away with]," or "[outcome] without [thing they dread]," or a blunt question that names their exact pain ("Still writing every caption from scratch?"). A number, timeframe, or named deliverable beats a clever line every time. If my promise is vague, ask me for the specific outcome before writing the headline. Then run the 5-second test yourself: read only the hero section back — could a distracted person tell you what they get and when it happens in 5 seconds? If not, cut words, don't add design to compensate.

**Buttons — never "Submit."** Every button (hero, form, final CTA) uses verb + outcome, first person, never the mechanism: "Save My Spot," "Get the Details," "I'm In," "Count Me In." If free, say so: "Get Free Access" beats "Register Now." Make buttons full-width or near-full-width with generous padding — a thumb needs to tap it without zooming in, never a small text link doing a button's job.

**Form fields — ask for the minimum.** Every extra field costs signups. Default to email only, or email + first name if I want reminder emails personalised. Don't add phone, company, or qualifying questions unless I tell you this is a paid workshop that needs to filter attendees first.

**The signup form — this is the most important part of the page.** Do NOT build a form that submits nowhere or just shows an alert. Instead:

- Leave an obvious HTML comment exactly where the form should go: `<!-- FORM GOES HERE — paste your email tool's embed code here -->`
- Below that, ALSO write me the plain-English steps for embedding a form from Kit, Mailchimp, or Flodesk (whichever I tell you I use) — where to click in their dashboard, what to tag/segment the signups with, and where to copy the embed code from.
- If I tell you I don't have an email tool yet, tell me plainly to set up a free Kit or Mailchimp account FIRST, before I put this page live anywhere — never suggest I collect emails into a spreadsheet by hand, that's a dead end that won't send reminder emails.

**Thanks page** — build this as a second `<section id="thanks">` in the same file (hidden by default, or a simple hash-based show/hide with a tiny bit of vanilla JS is fine), containing: a confirmation with the workshop name and date/time repeated, a line telling them to check their inbox and add it to their calendar now, and one line inviting them to share the page link with someone who needs it.

**Voice rules:** Australian English (colour, organise, analyse). Direct and warm, zero corporate filler, short sentences. Never use: "dive in", "game-changing", "unlock your potential", "in today's fast-paced world", "Whether you're X, Y, or Z". No emojis anywhere on the page (a ★ character is fine if you want a bit of texture).

MY WORKSHOP CONTEXT (paste your answers, or your workshop-extractor summary):

- Workshop title:
- One-line promise:
- My 1–3 takeaways:
- Date, time, and timezone:
- Length:
- Price (or FREE):
- What attendees need:
- Live only, or live + replay (and replay window):
- My bio / receipts / the human bit:
- My email tool (Kit / Mailchimp / Flodesk / none yet):
- My brand colours + fonts (leave blank to use the defaults above):

Return the complete HTML file, nothing omitted or truncated.

---

**After ChatGPT replies:** save it as `my-workshop-landing-page.html`, open it in your browser to check it looks right, then paste in your email tool's embed code where marked. To get it live: drag the file into [app.netlify.com/drop](https://app.netlify.com/drop) and it hands you a working URL in seconds — no account needed to try it. (If the reply gets cut off, ask ChatGPT to continue from where it stopped and paste the two halves together.)
