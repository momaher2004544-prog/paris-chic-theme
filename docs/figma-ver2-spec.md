# Paris Chic · Delivery — VER.2 Home Spec

Source: Figma file `qgDXKs0H0JQ0lMBx0rIs7x` ("Paris Chic · Delivery").
Canonical frame: `552:3448` — "Home – Desktop · UI VER.2 (Team feedback, for review)".
Mobile frame: `552:3663` — "Home – Mobile · UI VER.2 (DRAFT — Nada feedback, for review)".
Rule: fetch one frame/node at a time, depth 3 or less.

> **Flag — font token conflict:** `agent.md` says body = Poppins, but Figma VER.2 uses **Montserrat** for all body/UI text. Per golden rule 4 this is flagged, not silently resolved. Build uses Montserrat per Figma.

---

## 0. Global tokens

### Colours
| Token | Hex | Use |
|---|---|---|
| Page / Off-white | `#F8F5F2` | page background, button text on dark |
| Deep Navy | `#0A1128` | header, footer, dark cards, text |
| Rouge Paris | `#A4161A` | primary CTA |
| Subtle Beige | `#EFEAE4` | trust band, chic club band, why band |
| Border | `#DDD8D0` | hairlines, chips, inputs |
| Muted | `#B5B8C4` | footer links, captions |
| Body Grey | `#43485C` | hero subtext, chips text |
| White | `#FFFFFF` | cards / inputs |

### Type scale
| Style | Font | Weight | Size / line | Notes |
|---|---|---|---|---|
| Heading/H1 | Playfair Display | 700 | 48 / 1.2 | hero headline |
| Heading/H2 | Playfair Display | 600 | 36 / 1.3 | section titles |
| Text/Subheading | Montserrat | 600 | 18 / 1.5 | exclusive pill, intro card |
| Text/Body | Montserrat | 400 | 16 / 26 | chic club body |
| Text/Small | Montserrat | 400 | 14 / 21 | footer links, card name |
| Text/Small Strong | Montserrat | 600 | 14 / 21 | footer titles, price |
| Text/Caption | Montserrat | 400 | 12 / 18 | copyright, chip |
| UI/Nav | Montserrat | 500 | 14 / 1 | header nav, tabs |
| UI/Label | Montserrat | 500 | 12 / 1.5, ls .1em, UPPER | product brand |
| UI/Chip | Montserrat | 500 | 12 / 1 | announcement |
| UI/Link | Montserrat | 600 | 14 / 1, underline | "All designers", "Shop now" |
| UI/Button | Montserrat | 600 | 14 / 1, ls .0857em, UPPER | all buttons |

Buttons: height 48, radius 2, padding 0 24. Solid = `#A4161A` bg + `#F8F5F2` text. Outline = 1px `#0A1128`, transparent.

---

## 1. Announcement bar — node `552:3657`
- Size: 1440 × 40, absolute top.
- Layout: row, centered, gap 11.
- Background `#F8F5F2`, bottom border `#DDD8D0` 1px.
- Text: **"Free delivery across the UAE"** — Montserrat 500, 12, `#0A1128`.
- Chevrons: 3.5 × 7, 1.5px stroke navy, one rouge accent.

## 2. Header — node `552:3662` / component `107:2302`
- Size: 1440 × 90.62, top offset 40 (below announcement).
- Background `#0A1128`, bottom border `#DDD8D0` 1px.
- Padding: content at x=120, y=20.
- Logo: 136 × 56 (image ref `1b1bf46b…`).
- Nav: starts x=214, y=19; items gap 18; labels Montserrat 500 14, `#F8F5F2`.
  - Figma text nodes confirm: **New arrivals**, **Our Story**. VER.2 nav set: **Eyewear / Designers / New arrivals / Our Story**.
- Search field: x=818, 221 × 38, radius 32, border `#DDD8D0`; icon 16; placeholder **"Search frames, designers"** in `#43485C`.
- Language/country: x=1052. EN pill (40 × 24, `#EFEAE4` bg) + AR (44 × 24); UAE flag 20 × 12 + chevron 14.
- Icons: x=1224, 96 × 20 — user, heart, bag (20px each).

## 3. Hero — node `552:3450`
- Size: 1440 × 445. Full-bleed background image (image ref `0679e804…`).
- Copy block: x=130, y=90, width 554; column, gap 24.
- H1: **"Born in Paris. / Inspired by the world."** Playfair 700 48/1.2 `#0A1128`, width 483.
- Subtext: **"Handpicked independent eyewear designers, starting in Paris and expanding across the world's fashion capitals. Each bringing a distinctive perspective and a story of its own"** — 14/20 `#43485C`, width 507.
- CTAs (gap 24, height 48, radius 2):
  - Solid rouge **"Shop Sunglasses"** → `/collections/sunglasses`
  - Outline navy **"Discover Optical Frames"** → `/collections/optical-frames`
- Exclusive pill: x=1025, y=278.38, 362 × 87.
  - Navy capsule `#0A1128`, radius 57.
  - Text: **"Exclusive at Paris Chic"** (18/1.5 600) + **"Pick your frame →"** (14/1.5).
  - Left circle: 87 × 87, bg `#EFEAE4`, 2px `#DDD8D0` border, image ref `e1d6b60d…`.

---

## 4. Shop the collection "Eyewear" — node `552:3466`
- Size: 1440 × 660. Padding 25 120 64; column, gap 24.
- Title: **"Eyewear"** — H2.
- Tabs (gap 36, bottom hairline `#DDD8D0`):
  - **Optical Frames** (active, 2px navy underline)
  - **Sunglasses**
- Gender chips (gap 8, radius 999, padding 12 16, border `#DDD8D0`): **Men / Women / Kids**.
- Slider: 1812 × 372; card width 281.5; gap 24.
- Intro card `552:3482`: 282 × 369, navy `#0A1128`, radius 4. Text **"Frames for every day"** (18/1.5 600) + **"Pick your frame"** (14 underline). Caption "Category image" is a placeholder annotation.
- Product card component `1:3867`: brand (UPPER 12/1.5 ls .1em `#43485C`), name 14/21, price 14/21 600, colour dots, wishlist, quick add, "See it on me" (Phase 2). Price example AED 1,250.
- Dots centered under slider (active = filled, tap area 24).

## 5. Designer spotlight — node `552:3493`
- Padding 35 120 16; column, gap 40.
- Title row: **"Discover Our Designers"** (H2) + **"All designers →"** (UI/Link underline).
- Carousel row: gap 20, white bg.
- Cards `1:3968`: 220 × 287.87, navy `#0A1128`, radius 3.12.
  - Name (14/1.5 600 `#F8F5F2`), **"Shop now →"** (10.92 underline).
  - Names: **Anne et Valentin, Bali Eyewear, izipizi, Le Petit Lunetier, Lesca**.

## 6. New arrivals — node `552:3526`
- Padding 48 120 64; gap 24.
- Title: **"New arrivals"** (H2).
- Brand chips (gap 10): **All** (selected navy) / **Anne et Valentin** / **Bali Eyewear** / **izipizi** / **Le Petit Lunetier** / **Lesca**.
- 4 product cards, gap 24, card 281.5, image area 282 tall `#EFEAE4` radius 2.
- Center button: outline **"View all new arrivals"**, 48h, radius 2.

## 7. Shop with confidence — node `552:3544`
- Background `#EFEAE4`; padding 24 120; gap 32; top+bottom 1px `#EFEAE4`.
- 4 service items, row gap 24; icon 20.
  - **Free delivery across the UAE** / "Delivered in 3–5 working days."
  - **Easy returns** / "Not the right fit? Return it within 14 days."
  - **Help on WhatsApp** / "Ask us about sizes, lenses or styles."
  - **Secure payment** / "Pay safely by card at checkout."
- Title 14/21 600 `#0A1128`; desc 12/18 `#43485C`.

## 8. Why Paris Chic — node `552:3803`
- Background `#EFEAE4`; padding 48 40 64; gap 32 (designed 1280).
- Title: **"Why Paris Chic"** Playfair 600 32/1.3 `#0A1128`.
- 4 cards, row gap 24 (total 1200).
  - Image area 160h, navy `#0A1128`, radius 4.
  - Title Playfair 600 20/1.25.
  - **Independent Designers** — "Discover independent eyewear designers from Paris and other fashion and design capitals."
  - **Distinctive Frames** — "Find eyewear beyond the usual mainstream names, with designs that express different perspectives and personal styles."
  - **Stories Behind the Designs** — "Get to know the designers, ideas, and creative vision behind each frame."
  - **Personal Guidance** — "Get helpful support to explore our selection and choose a frame that suits your style."

## 9. Chic Club — node `552:3570`
- Background `#EFEAE4`; padding 48 120; row, gap 48.
- Title: **"Join the Chic Club"** (H2).
- Body: **"New designers, new arrivals and members-only offers. Get 25% off your first online order."** 16/26.
- Form: email input 320 × 48, white, border `#DDD8D0`; button **"Join the Chic Club"** solid rouge 48h.

## 10. Footer — node `552:3579`
- Background `#0A1128`; padding 64 120 32; gap 40.
- Brand & contact (250 wide): logo 210 × 74; **"Contact us on WhatsApp"**, **"+971 54 310 1985"**, **"support@parischic.ae"**.
- Columns (gap 60):
  - **Top categories**: Designers, Eyeglasses, Sunglasses, New arrivals, Our picks
  - **Customer Care**: Shipping and Delivery, Refund & Return Policy, Privacy Policy, FAQ
  - **About Paris Chic**: About us, Refund & Return Policy, Contact us, Blog
- Social icons + "We accept" payment row.
- Copyright: **"© 2026 DIORAVISION EYEWEAR TRADING L.L.C. All rights reserved."** 12/18 `#B5B8C4`.

---

## Build status (this step)
Building **only**: announcement bar + header + hero. All other sections are specced above but not wired into `templates/index.json` yet.
