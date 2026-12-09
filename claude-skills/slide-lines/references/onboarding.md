# First-run setup

Run this once, the first time someone uses /slide-lines, when `~/.slide-lines/PROFILE.md` doesn't exist yet.

**Rules for the setup:**
- Three short rounds. Ask each round in one message, then wait for the answer.
- Never more than three questions in one message.
- Every question can be skipped. "Skip" or "don't know" is a fine answer; use the default and move on.
- Talk to them as "you". Keep it friendly and quick.
- **Setup is only about them, not this deck.** Don't ask about the deck they brought or its script during setup. That question comes once, when the review starts.

Open with one line: "Quick setup before your first review. Three short rounds, about three minutes, and you can skip anything."

## Round 1: Your talks

Ask:
1. What do you usually present? (workshops, keynotes, webinars, sales presentations, lesson videos, pitches, something else)
2. Who's usually in the room?
3. Australian, British or US spelling?

## Round 2: Show me a talk that went well (optional)

Make the folder first: `mkdir -p ~/.slide-lines/examples`

Then ask:

> Got a talk that went really well? Drop the slides (a PDF is easiest) into the examples folder I just made: `~/.slide-lines/examples`. If you have the script, speaker notes or a transcript of the recording, add that too. From your own talks I learn how your best slides look AND how you word them. Slides you love from someone else are welcome as well, but from those I only learn the layout, never their words. Or say "skip".

Your own past talks teach their voice as well as their format. Only someone else's deck is limited to format.

If they skip, use the defaults in `profile-template.md`.

If they add examples:
1. Read every file in the folder. Look at the slides as pictures as well as reading the words.
2. Work out what their good slides do. Look for:
   - how long their lines are (count the words on a few slides)
   - how they word story slides, question slides and activity slides
   - how they use photos and screenshots
   - words and phrases they use a lot
   - what's on the slide versus what's left for them to say
3. Write 4–6 patterns, each with one real example from their files. For example: "Story slides are one short past-tense line, then a photo. ('I booked my first client from a Facebook comment.')"
4. Show them the patterns and ask: "Sound right? Anything to change?" Then wait. Round 3 goes in the next message, not this one.
5. Mark anything learned from someone else's deck as **format only**. Never use another person's words as the user's voice.

Only one example and no script? Still learn the format (line length, layout, photo use). Say the voice patterns will get better once they add a script or transcript.

## Round 3: Your rules

Ask:
1. Any words or phrases you never want on a slide?
2. Anyone you mention in talks who has already said yes to being named or shown (clients, students, friends)?
3. Your handles, website and any links that go on your slides? (I'll check the spelling every time.)

## Save the profile

Fill in `profile-template.md` with their answers and the patterns from Round 2, and save it as `~/.slide-lines/PROFILE.md`. Write it in plain English, so they can open it and read it.

Then say:

> Done. Your profile is saved at `~/.slide-lines/PROFILE.md`, and you can change anything by telling me. Ready for your deck? A PDF is easiest, plus your script or a voice memo run-through if you have one.

If they already gave you a deck before the setup, skip "Ready for your deck?". Say the profile is saved and go straight into the review (Step 1 of SKILL.md).

## Adding examples later

If they say "add this to my examples" or drop new files in the folder, read the new files, update "What my good slides do", and show them what changed.
