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

## 2026-12-09 — Repo consolidation + email switch

**Repo consolidation**
- All CRC files moved into single repo `katjabr/Close-Read-Co`
- `CLAUDE.md` added to repo with session startup instructions and brand voice pointer

**Email platform switch**
- Kit → MailerLite
- Embedded MailerLite forms replaced Kit forms on `index.html` and `free.html`
- closereadco@gmail.com is the CRC email account (separate from katjabrooks@gmail.com)

**Brand voice guide**
- `brand/brand-voice.md` added to repo
- Covers tone, language rules, what to avoid, student-page rules

---

## 2026-12-10 — Polish + new pages

**Wordmark fix**
- "Co." with period applied consistently across all pages (header wordmark + page titles)

**Social + footer**
- Social links added to all footers

**Pinterest**
- Domain verification tag added to site

**Writing Roadmap page**
- New page: `roadmap.html`
- Grades 6–12, covers every writing type, CCSS-aligned
- Purpose: SEO entry point + demonstrate CRC's scope before products exist

**Shop page**
- `shop.html` exists (placeholder/early)

**Email logo**
- Clean main logo added for email headers: `brand/logos/A-primary-email.png`

---

## Decisions on record

| Decision | Date | Notes |
|----------|------|-------|
| Launch date: 03/01/2027 | early sessions | Hard target |
| No teacher dashboard | early sessions | District approval barrier; not worth it pre-launch |
| No paid downloads | early sessions | Revenue trigger is save/dashboard feature later |
| Direct sales only, no TpT | early sessions | closereadco.com is the store |
| Free resources open access (no gate) | 2026-12-07 | Teachers share URLs; remove all barriers pre-launch |
| Kit → MailerLite | 2026-12-09 | Platform switch |
| Two business streams | ongoing | Writing resources + AI workshop for teachers |
| North Star products | ongoing | Writing Box (resources), AI Workshop Kit (workshop) |
| Competitor models | ongoing | Chomping at the Lit (resource shop), Wright Mode (AI workshop) |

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

## Still to build

- Writing Box (first paid product) — CEO Teacher Module 16 (Mind Mapping) is the next session
- About page photo (warm-gray placeholder still showing)
- @closereadco TikTok handle — claim manually
- Second free resource
- Welcome email sequence in MailerLite
