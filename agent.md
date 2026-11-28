# AGENTS.md: Paris Chic Shopify theme (Sense-based)

Read this fully before touching any file. It is short on purpose. If a rule here conflicts with a chat instruction, the chat instruction wins, but say so.

## 0. Project in 5 lines
- Client: Paris Chic (parischic.ae), Dubai eyewear boutique. Store: `paris-chic-uae-2.myshopify.com`.
- Theme: Shopify **Sense** (free), rebuilt from the paid Ella theme. This folder is a theme export.
- Bilingual: EN + AR (RTL). French requested later.
- Design source of truth: Figma "Paris Chic · Delivery". **VER.2 (Team feedback)** beats VER.1.
- Figma file key: `qgDXKs0H0JQ0lMBx0rIs7x` ("Paris Chic · Delivery"). Fetch one frame/node at a time, depth 3 or less.
- My scope (Mo): theme, Liquid, CSS, JS, page templates, integrations, technical SEO. NOT catalog, tagging, product photos, or ops.

## 1. Golden rules (the "no slop" rules)
1. **Read before you write.** Open the file and the files that include or render it. Never edit from memory or assumption.
2. **Smallest diff that solves the task.** No drive-by refactors, renames, reformatting, or "cleanups" outside the task.
3. **One task at a time.** Finish, verify, report. Then the next.
4. **Never invent content.** No lorem ipsum, fake reviews, fake stock/urgency counters, fake countdowns, placeholder phone numbers or emails. If copy or an asset is missing, leave a clearly marked `TODO(content)` and list it in your report.
5. **No hardcoded user-facing strings.** Every visible string goes through `locales/en.default.json` and `locales/ar.json` (`{{ 'key' | t }}`). Add both keys together.
6. **No new apps, libraries, or CDN scripts** without asking. Vanilla JS and CSS only.
7. **Don't touch what you weren't asked to touch.** If you spot another bug, log it under "Noticed, not fixed" in your report. Do not fix it silently.
8. **If unsure, ask one specific question.** Don't guess and build on the guess.

## 2. Anti-time-waste rules
- **Two strikes:** if the same command or approach fails twice, STOP. Report the exact error and what you tried. Do not try a third variant of the same idea.
- Don't re-audit the whole theme at the start of every task. Grep for what you need.
- Don't rewrite a file when an edit works. Don't regenerate big files "to be safe".
- Don't narrate every step. Work, then give the report in section 6.
- Don't install packages, upgrade the CLI, or run `npm audit`/formatters unless asked.
- If a task needs something only I can do (Shopify Admin changes, uploading files to Content → Files, logging in), say so immediately and continue with what's unblocked.

## 3. Shopify CLI safety
- Preview: `shopify theme dev --store paris-chic-uae-2.myshopify.com` (run inside the theme root, where `layout/ sections/ templates/ config/ locales/` live).
- Lint after every change set: `shopify theme check`. Fix errors you introduced; don't touch pre-existing warnings.
- **NEVER** run `shopify theme push` without `--unpublished` or an explicit theme ID. **NEVER** push to or publish over the live theme. **NEVER** run `shopify theme pull` over local files without asking. Local and live have diverged on purpose, and pulling can wipe work.
- Auth problems (token expiry, Brave Shields blocking the login page) are mine to fix. Report them, don't loop on them.
- Missing images (grey box / broken icon) are usually files that live in the store's Content → Files, not in the export. Check the Network tab URL / `templates/index.json` before "fixing" CSS.

## 4. Design and brand system
**Colors (brand guide, use CSS variables, never raw hex in components):**
| Token | Hex | Use |
|---|---|---|
| Deep Navy | `#0A1128` | header, footer, dark sections |
| Off-White | `#F8F5F2` | page background |
| Rouge Paris | `#A4161A` | primary CTAs |
| Turquoise Pop | `#17C3B2` | sale tags, small accents |

If Figma tokens disagree with these, **stop and flag it**. Don't pick one.

**Buttons:** two tiers only. Primary = Rouge Paris. Secondary = Deep Navy. No third style.
**Fonts:** headings Playfair Display (EN) / El Messiri (AR). Body Poppins (EN) / Tajawal (AR).
**Layout:** desktop frame is 1440px. Match Figma spacing, not "close enough". Mobile must be checked at 375px.
**RTL:** `dir="rtl"` is set conditionally in `theme.liquid`. Use logical CSS (`margin-inline-start`, `padding-inline-end`, `inset-inline`) instead of left/right. Flip arrows and icons that imply direction. Test every change in AR.
**Images:** always use `image_url` with `width`, explicit `width`/`height` attributes, and `loading="lazy"` except for the hero/LCP image (eager + `fetchpriority="high"`). Prefer WebP.

## 5. Quality bar (Definition of Done)
A task is done only when ALL of these are true:
- [ ] Works on desktop (1440) and mobile (375), in EN and AR/RTL.
- [ ] Matches the Figma frame for that section (VER.2). Note any intentional deviation.
- [ ] `shopify theme check` shows no new errors.
- [ ] No hardcoded strings; `en` and `ar` keys both added.
- [ ] No console errors, no layout shift, no new render-blocking CSS/JS.
- [ ] Section is editable in the theme editor (schema settings + blocks, sensible defaults, presets when needed).
- [ ] Empty states handled (no image, no products, 0 results).
- [ ] You looked at it in the running preview, not just read the code.

Performance targets: keep Lighthouse mobile performance at 90+. Don't add blocking scripts; defer non-critical CSS/JS.

## 6. How to report back (always use this format)
```
DONE: <one line, what changed and why>
FILES: <list of files touched>
VERIFIED: <what you checked: preview, mobile, RTL, theme check>
NEEDS ME: <content/assets/admin actions you're blocked on, or "none">
NOTICED, NOT FIXED: <other issues you saw, or "none">
```
No long summaries. No restating the task.

## 7. Known context and traps
- Local theme and live theme **diverge**. Local is the source of truth. Don't assume live matches.
- Hero slideshow: a past bug wrapped slides 2+ in `{% if forloop.first %}`. Don't reintroduce `forloop.first` wrapping around repeated slide markup.
- Color swatch filter was **removed on purpose** (client decision). Root cause is missing tags in Shopify Admin, not theme code. Don't rebuild or "fix" it.
- Product image background inconsistencies and tag/count mismatches are catalog/photo issues, not theme bugs. Report them, don't code around them.
- Contact phone must be **+971 54 310 1985**. If you see another number, flag it.
- Reserve a Fitting links to `/pages/reserve-fitting`. Chic Club lives at `/pages/chic-club` and signup uses Shopify native customer accounts (`/account/register`).
- Never ship fake urgency (countdowns, fake "only 2 left"). Live purchase notifications, if present, must be capped to 2-3 and only for in-stock products.
- Social links: use official brand icons for Instagram, Snapchat, TikTok, Facebook, and make sure each one actually links somewhere.
- Arabic: translate everything except discount codes and brand names.
- Saudi (KSA) store is a separate store/theme later. Don't mix KSA-specific content into the UAE theme.

## 9. Task log (mandatory)
Append one entry to the log at the end of **every** task, before reporting back. Never edit or delete past entries.

Format:
```
### YYYY-MM-DD HH:MM — <short title>
- DID: <what changed and why>
- FILES: <files touched>
- VERIFIED: <preview / mobile / RTL / theme check>
- NOTES: <blockers, assets, follow-ups>
```

## 10. Log

### 2026-11-28 18:56 — Figma access + theme/assets orientation
- DID: Read agent.md; located Figma file key for "Paris Chic · Delivery" from the exported chat and confirmed API access (file + page/canvas tree fetched). Mapped current theme (Sense export: 72 sections, parischic-* custom sections, templates, config, 50+ locales EN/AR) and the assetsNEW folder (icons, images, swatches + brand/product/ugc subfolders).
- FILES: agent.md (added section 9 logging rule + this log)
- VERIFIED: Figma get_figma_data returned full canvas/section tree; theme + assetsNEW listings confirmed.
- NOTES: Figma fileKey `qgDXKs0H0JQ0lMBx0rIs7x`. Source of truth = VER.2 (Team feedback) on canvas "Phase 2 · Home · Desktop". Assets live in `assetsNEW/` (not yet wired into theme).

## 8. Current priorities (update as they change)
1. Hero image/video and floating "Exclusive at Paris Chic" card rendering correctly.
2. Align the homepage to Figma **VER.2**: Eyewear tabs, Discover Our Designers, New arrivals, Chic Club strip; nav: Eyewear / Designers / New arrivals / Our Stories.
3. Restore IZIPIZI in Brands We Carry; add carousel arrows.
4. Add the "1-Year Warranty" trust point (home Why Paris Chic as the 4th point, product pages, FAQ).
5. Contact info (phone, email, map) restored on the site.
6. Mobile Home pass against the Figma mobile frame.