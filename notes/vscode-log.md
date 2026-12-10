# Close Read & Co. — Build Log
*What we built and decided, session by session.*

---

## 2026-12-07 — Site launch

**Brand approved and locked**
- Brand board finalized: Paper Cream #FDFAF6, Terracotta #B5573F, Warm Gray #DDDCD4, Deep Sage #56654F, Ink #262525
- Fonts: Fraunces (headings), Work Sans (body) — self-hosted as woff2, no Google Fonts dependency
- Logo: glasses wordmark with italic ampersand
- Old brand (Caveat Brush, aubergine) deleted; 12/06/2026 board is the only approved version

**Site built and deployed**
- Stack: pure HTML/CSS/JS, no framework
- Hosting: Vercel, connected to GitHub repo `katjabr/Close-Read-Co`
- Domain: closereadco.com
- Pages live: `index.html`, `about.html`, `free.html`, `posts/2026-12-07-your-students-can-write.html`, `resources/writing-bingo.html`
- Google Analytics wired: G-FKT80KP9FQ
- No-cache headers on HTML via `vercel.json` (fixed CDN version inconsistency)

**Email capture**
- Kit form ID 10299411 wired on homepage and free page
- Branded success state (no redirect to Kit page)

**Free resource: Writing Bingo**
- 5×5 bingo card, writing-focused tasks, CRC brand
- Built on the 5Cs framework (Claim, Concrete Evidence, Context, Commentary, Connect) without naming it
- No email gate — open access, teacher-shareable
- Lives at `/resources/writing-bingo.html`, linked from `/free.html`

**First blog post**
- "Your students can write" — published at `/posts/2026-12-07-your-students-can-write.html`
- Topic: reclaiming student writing identity before winter break

**Key language rules locked**
- "Argumentative writing" not "argument essay"
- No em dashes, no red-pen imagery, no marketplace names
- Student pages: black ink on white, small terracotta labels only
- Never copy Kayse Morris (CEO Teacher) or Brooke Wright (Wright Mode) wording or framework names

---

## 2026-12-09 — Repo consolidation + email switch + MailerLite build

**Repo consolidation**
- All CRC files moved into single repo `katjabr/Close-Read-Co`
- Local clone: `/Users/tristiepurdie/Close-Read-Co/`
- `CLAUDE.md` added to repo with session startup instructions and brand voice pointer
- Two-repo structure made permanent: HQ (katjabrooks-hq) for Katja Brooks LLC ops; this repo for all CRC work

**Email platform switch**
- Kit → MailerLite (Kit automations are paid; MailerLite free plan includes automations up to 1,000 subscribers)
- Embedded MailerLite forms replaced Kit forms on `index.html` and `free.html`
- closereadco@gmail.com is the CRC email account (separate from katjabrooks@gmail.com)

**MailerLite setup**
- Domain closereadco.com verified via Cloudflare
- SPF record merged: `"v=spf1 include:_spf.mx.cloudflare.net a mx include:_spf.mlsend.com ~all"`
- Sender identity: Close Read & Co. / hello@closereadco.com (account ID: 2859734)
- Three subscriber groups created: Early Access, Curiously Curriculum, Boxed In
- Two forms built and embedded:
  - Launch Waitlist (`rvKYWq`) on `index.html` — heading "Get Early Access"
  - Roadmap (`GEtafN`) on `free.html` — heading "Your Road to Writing"
- Automation 1 (Early Access Welcome): trigger = joins Early Access group, subject "You're in." — live
- Automation 2 (Roadmap Welcome): trigger = joins Curiously Curriculum group, subject "Your Road to Writing." — in progress, Roadmap button links to closereadco.com/free as placeholder

**Brand voice guide**
- `brand/brand-voice.md` added to repo
- Covers tone, language rules, what to avoid, student-page rules

**Freebie: Argumentative and Analytical Writing Scope and Sequence**
- File written: `2026-12-08-argumentative-analytical-writing-scope-sequence.md`
- Content: grade-by-grade argumentative writing progression, grades 6-12, using the 5Cs framework
- Grade 6: paragraph-level claim with evidence → Grade 12: timed analytical essay + revision portfolio
- Needs Canva PDF design before the Roadmap button can link to a real download

---

## 2026-12-10 — Polish + new pages + infrastructure

**Wordmark fix**
- "Co." with period applied consistently across all pages (header wordmark + page titles)

**Social + footer**
- Social links added to all footers

**Pinterest**
- Domain verification tag added to site

**Writing Roadmap page**
- New page: `roadmap.html`
- Grades 6-12, covers every writing type, CCSS-aligned
- Purpose: SEO entry point + demonstrate CRC's scope before products exist

**Shop page**
- `shop.html` added (placeholder; button for Scope and Sequence freebie commented out pending PDF)

**Email logo**
- Clean main logo added for email headers: `brand/logos/A-primary-email.png`

**TikTok**
- @closereadco claimed and live

**iCloud CEO Ecosystem**
- All business folders moved under `The CEO Ecosystem/` in iCloud
- `Spark Sessions/` created as the ideas folder
- Natasha's Haven Inc. placed there: nonprofit in honor of Katja's sister, will serve low-income families and illiteracy. Cannot focus on it until CRC and KB LLC generate consistent income.
- Grace Brooks established as the author persona for any books written in the ecosystem
- OmniCore dissolved; Pencil2Paper is now Close Read & Co.

**Codex VS Code extension**
- Included in ChatGPT Plus via `openai.chatgpt` extension
- Installation attempted; failed; deferred — Claude Code remains primary tool

---

## Decisions on record

| Decision | Date | Notes |
|----------|------|-------|
| Launch date: 03/01/2027 | early sessions | Hard target |
| CRC will be its own LLC | 2026-12-07 | Not a DBA under Katja Brooks LLC |
| Direct sales only, no TpT | early sessions | closereadco.com is the store |
| Free resources open access (no gate) | 2026-12-07 | Teachers share URLs; remove all barriers pre-launch |
| Kit → MailerLite | 2026-12-09 | Kit automations are paid; MailerLite includes them free up to 1,000 subscribers |
| Single opt-in | 2026-12-09 | Building from zero; double opt-in reduces conversion at launch |
| Two business streams | ongoing | CRC writing resources + AI workshop for teachers |
| North Star: writing resources | ongoing | Chomping at the Lit (Sam) — literary analysis resource shop, 500+ products, $29.99/mo membership |
| North Star: AI workshop | ongoing | Wright Mode (Brooke Wright) — Reels + AI workshop model; never copy wording or framework names |
| Format-neutral copy at top level | ongoing | Don't lock shop/marketing language to "boxes" |
| Bible verse on every Writing Box | 2026-12-08 | Faith element; page 2 placement recommended |
| 4-layer copyright protection | 2026-12-08 | Automatic + terms of use + US Copyright Office registration + buyer-unique watermarks |
| Identity generator dual purpose | 2026-12-08 | Student PII protection + buyer copyright traceability |
| Tech stack: Payhip/Stripe/Cloudflare | confirmed | Lemon Squeezy shut down March 2027 — never use it |

---

## Site pages (live)

| URL | Status |
|-----|--------|
| closereadco.com | Live |
| closereadco.com/about.html | Live |
| closereadco.com/free.html | Live |
| closereadco.com/roadmap.html | Live |
| closereadco.com/shop.html | Early placeholder |
| closereadco.com/resources/writing-bingo.html | Live |
| closereadco.com/posts/2026-12-07-your-students-can-write.html | Live |

---

## Still to build (as of December 10, 2026)

**Priority 1 — lead magnet**
- Build Canva PDF for the Argumentative and Analytical Writing Scope and Sequence freebie (CRC brand colors)
- Upload to Payhip; activate button on shop.html
- Update Automation 2 button link once PDF is live

**Priority 2 — MailerLite**
- Finish Automation 2 (Roadmap Welcome)
- Confirm single opt-in in MailerLite Subscribe Settings
- Connect Payhip to MailerLite (E-commerce integration tab)
- Build Automation 3 (Post-Purchase Welcome) — after Payhip connected
- Downgrade MailerLite from 14-day trial to free plan before trial ends

**Priority 3 — CEO Teacher**
- Complete Module 16 (Creating Digital Products) — Lessons 4 and 5

**Priority 4 — TikTok**
- TikTok background graphic — Canva, 1080x1920px, CRC brand colors

**Later**
- Rename scope and sequence file: `argument-analytical` → `argumentative-analytical` in filename
- Build CRC Product Finisher template in Canva (PDF cover, Bible verse, terms of use, about, related products, lead magnet ad)
- Write terms of use with 4-layer copyright language
- Pull BINGO doc from Google Drive (student activity for the Writing Box)
- Map out Version B of AI grading web tool
- Confirm Founding Teachers beta dates — proposed 01/11-01/22/2027
- Fix brand board font sample in Canva ("Every writer starts on paper.")
- Add "Build the writer before you build the essay." to brand voice guide
- About page photo (warm-gray placeholder still showing)
