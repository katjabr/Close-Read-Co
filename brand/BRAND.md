# Close Read & Co brand guide (for code)

The full brand kit lives in the Close Read & Co Brand Kit design system:
https://claude.ai/artifact/SA41SiuRe8q9CnpnPVxT6G

This folder holds the same brand as code:

- `tokens.css`: CSS variables, Google Fonts import and the `.crc-highlight` class. Import it first on every page.
- `tokens.json`: the same tokens as data, copied from the design system.

If the two ever disagree, the design system wins. Update it first, then copy the change here.

## Rules for anything built in this repo

- Background `--paper`, body text `--ink`, titles `--aubergine`, secondary text `--slate`.
- Accents: `--moss` (earthy), `--teal` and `--terracotta` (pops). One pop per piece. Terracotta is never text; teal is text only at 24px and up.
- `--marigold` is a fill only. Text on it is `--on-marigold` (aubergine). Never use marigold as a text color.
- `--red-pen` means "something to fix." Never put it on marigold.
- Titles and h1/h2 in Caveat Brush (28px and up, short phrases only), everything else in Atkinson Hyperlegible. Sentence case.
- One highlighter swipe per heading, on 1-3 key words.
- Body text at least 16px on screen. Text contrast at least 4.5:1.
- No gradients, drop shadows, emoji, stock photos of children, or marketplace names (no "TpT" or "Teachers Pay Teachers").
- Grades 6-12, any text.
