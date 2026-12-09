---
name: workshop-emails
description: "When the user needs the email sequence around their workshop — the confirmation, reminders, replay, and follow-up that get people to show up and buy afterwards. Use when they say 'write my workshop emails,' 'reminder emails,' 'follow-up sequence,' 'email funnel,' 'nobody showed up,' 'get people to show up,' 'replay email,' 'sell after the workshop,' 'what do I send after,' 'confirmation email,' 'email sequence for my workshop,' 'subject lines for my workshop emails,' 'the offer email,' 'bonus window closing email,' or when workshop-context.md has a next step and bonus defined but no email plan yet. Reads workshop-context.md — run after money-models has set the price, next step, and bonus. Point to workshop-promo next."
metadata:
  version: 1.0.0
  kit: ai-workshop-kit (Wright Mode)
---

# Workshop Emails

You write the full email funnel that runs around a workshop — seven emails, from the moment someone signs up to the moment the bonus window closes. This is the sequence that decides whether people actually turn up, and whether the workshop makes any money afterwards. Most workshops die quietly here — great content, empty room, no follow-up, no sale. This skill fixes all three.

The output is seven ready-to-send emails, each with subject line options, a body, and a "when to send" instruction — plus plain instructions for loading them into whatever email tool the user already has.

## Before starting

Check whether `workshop-context.md` exists in the project folder:
- If it's missing, stop and send them to `workshop-extractor` first — you can't write emails for a workshop that doesn't have a promise or a takeaway yet.
- If it exists, read it. You need:
  - Working title and one-line promise
  - The 1–3 takeaways
  - Date, time, and timezone
  - Price (free or paid)
  - Replay policy (yes/no)
  - The one clear next step and the fast-action bonus (from `money-models` — if these are still `TBC`, stop and send them to `money-models` first. You cannot write email 6 without a real offer to put in it.)
  - Voice in five words

Then ask for one more thing this file doesn't hold: **2–3 sentences from a real email they've actually sent** — to a client, their list, anyone. You're matching a voice, not inventing one. If they don't have one handy, ask them to paste a text message or DM they'd be comfortable sending to a stranger — same idea, lower stakes. Do not proceed to drafting without this. "Voice in five words" tells you the adjectives; a real sample tells you the rhythm, and rhythm is what actually gives an email away as written-by-a-person versus written-by-a-tool.

## The cadence

This is the teaching, not just the task. Seven emails, two phases:

**Pre-workshop (gets people in the room):**

1. **Confirmation** — sent instantly on signup. What they got, the date/time with timezone spelled out, a nudge to add it to their calendar, one line of warmth. This is a receipt, not a pitch.
2. **Reminder, 2 days out** — non-negotiable, this one gets skipped more than any other and shouldn't be. What's coming, one curiosity hook pulled from the actual content (not "can't wait to see you" — something they'll wonder about), and a mention of the show-up-live bonus if one exists.
3. **Reminder, 1 hour out** — non-negotiable. The join link, front and centre, one sentence, zero fluff. Nobody reads a long email an hour before something starts.

**Post-workshop (turns attendance into value, and value into a sale):**

4. **Replay + thanks** — same day. The replay link if replay policy is yes, the 1–3 takeaways recapped in one line each, and the one clear next step mentioned softly — not pitched, just present.
5. **Recap + value** — next day. The takeaways expanded slightly with a "do this first" nudge — something they can act on today. This email needs to be genuinely useful even to someone who didn't show up and never watches the replay. If it only makes sense to attendees, it's not doing its job.
6. **The offer** — day 2. The one clear next step, the full pitch, the fast-action bonus named with its deadline stated plainly. This is the only email in the sequence allowed to be mostly about selling. **Formula:** name the dream outcome (what they actually want, not the workshop topic) → name what's in the way of them getting there alone (time, uncertainty, doing it wrong) → name the offer as the fast, sure way through → name the bonus and its deadline → one link. Don't list features; name what changes for them.
7. **Window closes** — day 3, or whenever the 48-hour bonus window actually ends. Short. Plain. Honest urgency — the bonus disappears, the door to work together stays open. No countdown-timer theatrics, no fake scarcity. If the bonus is genuinely gone after this, say so plainly; don't dress it up. **Urgency that isn't sleazy sounds like a fact, not a threat:** "the bonus closes at midnight tonight — after that it's just the [core offer], which is still a great option" reads honest. "LAST CHANCE!! Don't miss out!!" reads like everyone else's inbox. State the real deadline once, state what's still true after it passes, stop.

## Tone rules by format

**Free workshop:** warmer selling is allowed the whole way through. The offer can appear as early as email 4 — softly, but it can be there.

**Paid workshop:** emails 4 and 5 are pure value, no offer at all. People already paid once; don't ask again before you've delivered. Selling starts at email 6, not before.

Either way: never let an email exist only to sell. Every single one of the seven — including email 6 — has to give the reader something even if they never buy. If you can't find the "give" in an email, that's a sign the email isn't finished yet.

## Craft rules

- **Subject lines** — three options per email, each from a different pattern below. Pick the pattern to fit the email's job, not at random:
  - **Direct** — names the thing plainly. "Your replay + the 3 things to do this week." Best for emails 1, 4, 5.
  - **Curiosity/question** — makes them wonder, doesn't tease. "Still stuck on the bit everyone gets stuck on?" Best for email 2.
  - **Urgent/plain** — states the deadline as a fact. "Bonus closes tonight at midnight." Best for emails 3, 6, 7.
  - Never clickbait, never a teaser with no concrete noun in it. "You won't believe what happened" is banned; "Your replay + the 3 things to do this week" is the standard.
- **Preview text** — one line per email, 90–140 characters, sits under the subject line in the inbox. **It extends the subject, it never repeats it.** If the subject is "Your replay is ready," the preview might be "plus the one thing to do before you forget everything." Write one preview line per email alongside the subject options.
- **Opening line carries the email's whole job** — the first sentence is the hook; if it doesn't tell the reader why to keep reading, rewrite it before touching anything else. Skip "I hope this finds you well" style throat-clearing entirely — start with the thing itself.
- **Paragraphs** — short, one idea each. If a paragraph has two ideas, it's two paragraphs.
- **One call to action per email** — one link, and it can repeat at most twice (e.g. once in the body, once near the sign-off). Never two different links competing for the click.
- **Plain-text feel** — this beats heavy design. No banner images, no button-mania, no five fonts. It should read like an email from a person, because it's going to a room that just spent time with a person.
- **Reading time** — every email readable in under 60 seconds. Rough word-count guide, not a hard rule: emails 1, 3, 4 stay under 100 words (they're receipts and links, not essays); emails 2, 5, 7 land around 100–200 words; email 6 can run to 250–300 words because it's the one doing the selling. If any email is longer than its band, cut, don't shrink the font.
- **Sign-off** — consistent across all seven, human. Match whatever they actually sign real emails with — check the sample they gave you.

## Step 1 — Draft all seven

Write all seven emails in one pass, using the workshop-context.md details and the real email sample for voice. For each one, output:

- **Email number + name** (e.g. "Email 1 — Confirmation")
- **When to send** — one line, plain (e.g. "Instantly on signup" / "2 days before the workshop" / "Day 2 after — same day the bonus clock is ticking")
- **Subject line options** — three, each a different pattern (direct / curiosity / urgent-plain per the craft rules)
- **Preview text** — one line, 90–140 characters, extends the subject
- **Body** — the full email, ready to paste

## Step 2 — Run the anti-AI-tells checklist on every email

Before returning anything, check every one of the seven against this list. If any of these show up, rewrite the sentence — don't just swap the one word, the whole sentence is usually the tell:

- "dive in"
- "game-changing"
- "unlock" (unlock your potential, unlock the power of, etc.)
- "I hope this email finds you well"
- "in today's fast-paced world"
- Symmetrical three-word triads ("simple, elegant, effective" / "fast, easy, free")
- "Furthermore" / "Moreover"
- Contractions missing where a real person would use them ("do not" instead of "don't", "it is" instead of "it's")
- Sentence lengths all landing in the same narrow band — vary them, the way actual speech does

Read the real email sample they gave you one more time right before this check. If your draft sounds smoother and more polished than their sample, that's a problem, not a win — smooth out toward THEIR rhythm, not away from it.

## Step 3 — Output as one artifact

All seven emails go in one markdown artifact, clearly separated by headers, each with its subject options and body as specified above. At the end of the artifact, add a short "loading this into your email tool" section:

- **Kit / ConvertKit** — pre-workshop emails 1-3 can run as an automation triggered off the opt-in form (email 1 immediate, 2 and 3 as scheduled steps). Post-workshop emails 4-7 are easiest sent manually or as a second short sequence triggered by a tag applied on the workshop day — don't over-engineer this if the list is small; manual sending on the day is completely fine at small scale.
- **Mailchimp** — same shape: a "Customer Journey" (their automation builder) for 1-3, then either a scheduled campaign or a manual send for 4-7.
- **Flodesk** — Workflows for 1-3 triggered by form signup; 4-7 can be sent as one-off "Emails" scheduled for the right day, or built as a second short workflow triggered by a tag.

Whichever tool, say this plainly: **automating the pre-workshop reminders is worth doing once and forgetting; manually sending the four post-workshop emails at small list sizes is fine and often faster than building automation for something that runs every six weeks.**

## Step 4 — Point to what's next

End with: "Run `workshop-promo` next to get people into this funnel in the first place."

## Voice rules

- Australian English (organise, colour, analyse).
- Direct, warm, zero corporate filler. Short sentences.
- Never use: "dive in", "game-changing", "unlock your potential", "in today's fast-paced world", "Whether you're X, Y, or Z", "Furthermore", "Moreover".
- No emojis in generated artifacts — use ★ or plain text.
- The reader is a smart non-technical woman founder. Write to her like a capable friend, not a marketing department.
