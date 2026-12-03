---
name: Caldera
description: Forge fire on warm limestone — flat, ultrabold, and printed.
colors:
  ember: '#fc5000'
  ember-ink: '#b23500'
  plasma-violet: '#524ae9'
  sulfur: '#f5f28e'
  pumice: '#e2e2df'
  limestone: '#f7f6f2'
  obsidian: '#070607'
  chalk: '#ffffff'
typography:
  display:
    fontFamily: 'PP Neue Corp Compact, Bebas Neue, Anton, ui-sans-serif, system-ui, sans-serif'
    fontSize: '189px'
    fontWeight: 400
    lineHeight: 0.94
    letterSpacing: '0.02em'
  headline:
    fontFamily: 'PP Neue Corp Compact, Bebas Neue, Anton, ui-sans-serif, system-ui, sans-serif'
    fontSize: '48px'
    fontWeight: 400
    lineHeight: 1
    letterSpacing: '0.02em'
  title:
    fontFamily: 'PP Neue Corp Compact, Bebas Neue, Anton, ui-sans-serif, system-ui, sans-serif'
    fontSize: '32px'
    fontWeight: 400
    lineHeight: 1
    letterSpacing: '0.02em'
  subheading:
    fontFamily: 'PP Neue Corp Compact, Bebas Neue, Anton, ui-sans-serif, system-ui, sans-serif'
    fontSize: '26px'
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: '0.02em'
  body:
    fontFamily: 'DM Sans, ui-sans-serif, system-ui, sans-serif'
    fontSize: '18px'
    fontWeight: 500
    lineHeight: 1.6
  body-sm:
    fontFamily: 'DM Sans, ui-sans-serif, system-ui, sans-serif'
    fontSize: '14px'
    fontWeight: 500
    lineHeight: 1.4
  label:
    fontFamily: 'ui-sans-serif, system-ui, sans-serif'
    fontSize: '12px'
    fontWeight: 400
    lineHeight: 1.2
rounded:
  small: '16px'
  medium: '20px'
  cards: '40px'
  inputs: '100px'
  pills: '800px'
spacing:
  '4': '4px'
  '8': '8px'
  '12': '12px'
  '16': '16px'
  '20': '20px'
  '24': '24px'
  '32': '32px'
  '40': '40px'
  '48': '48px'
  '56': '56px'
  '64': '64px'
  '80': '80px'
  '92': '92px'
components:
  action-primary:
    backgroundColor: '{colors.ember}'
    textColor: '{colors.obsidian}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  action-primary-hover:
    backgroundColor: '{colors.obsidian}'
    textColor: '{colors.chalk}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  action-quiet:
    backgroundColor: 'transparent'
    textColor: '{colors.obsidian}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  action-quiet-hover:
    backgroundColor: 'transparent'
    textColor: '{colors.ember-ink}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  action-dark:
    backgroundColor: 'transparent'
    textColor: '{colors.chalk}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  action-dark-hover:
    backgroundColor: 'transparent'
    textColor: '{colors.ember}'
    rounded: '{rounded.pills}'
    padding: '12px 24px'
  tag-sulfur:
    backgroundColor: '{colors.sulfur}'
    textColor: '{colors.obsidian}'
    rounded: '{rounded.pills}'
    padding: '4px 12px'
  card-limestone:
    backgroundColor: '{colors.limestone}'
    rounded: '{rounded.cards}'
    padding: '40px'
  nav-pill:
    backgroundColor: '{colors.limestone}'
    rounded: '{rounded.pills}'
    padding: '12px'
  band-ember:
    backgroundColor: '{colors.ember}'
  band-obsidian:
    backgroundColor: '{colors.obsidian}'
    textColor: '{colors.chalk}'
---

# Design System: Caldera

## Overview

**Creative North Star: "Caldera"**

Caldera is forge fire on warm limestone. The canvas is raw warm plaster (Pumice #e2e2df); content sits on it as limestone slabs, and the one aggressive chromatic voice — Ember #fc5000 — reads as glowing metal pressed into the surface rather than pigment laid on top of it. Nothing in the system is lifted: no shadow, no bevel, no gradient except the halftone screen. Depth is tonal (Pumice → Limestone → Ember or Obsidian) and articulated by 1.5px dotted Obsidian rules.

The type carries all the structural weight. PP Neue Corp Compact (substituted by Bebas Neue, then Anton) is set at architectural scale — 48px for a page or section heading, 80–96px for an opening claim, 189px for the largest — and never below 26px, because the ultrabold compressed face loses its industrial character the moment it shrinks. Against it, DM Sans at Medium (500) is the only body weight: a humanist counterpoint that stays quiet so the display type is the loudest thing in any composition.

The page behaves like a printed catalogue: year chapters, specimen rows, a dated employment spine, all divided by dotted rules. The halftone screen — Ember dots over a Plasma Violet to Ember gradient — is the one image the system makes on its own, and it stands in wherever photography does not exist yet.

**Key Characteristics:**

- Flat and unshadowed at every elevation; depth by tone and rule, never by blur
- Ultrabold compressed display type from 26px to 189px, positive tracking throughout
- One aggressive accent (Ember) with a darkened text weight (Ember Ink)
- Pill controls at 800px, cards at 40px, dotted 1.5px rules as the only divider
- A single authorial motion grammar: blocks are printed, poured, or drawn in, once

## Colors

**Palette character.** A warm monochrome of plaster and near-black, broken by one volcanic orange. Every grey carries a trace of yellow, so the orange reads as heat inside the same material rather than a sticker on a neutral UI.

### Primary

- **Ember** (#fc5000): the only aggressive chromatic voice. Fills the primary action pill, the page's one Ember band, the employment-timeline dots, the nav's active dot, list markers, and the text selection background. Its rarity is what makes it read as heat.
- **Ember Ink** (#b23500): the same hue, darkened until it can be read. Every hover label, hover border, and running-text link hover on Pumice or Limestone uses this instead — 4.76:1 on Pumice and 5.71:1 on Limestone, against Ember's 2.57:1 and 3.09:1. Never a fill.

### Secondary

- **Plasma Violet** (#524ae9): the halftone screen's gradient base, and nothing else. It is never a control, never text, never a flat fill.

### Tertiary

- **Sulfur** (#f5f28e): tag and category pills, and the availability badge in the hero rail. Always carries Obsidian text (17.31:1).

### Neutral

- **Pumice** (#e2e2df): the page canvas on every surface, and the browser chrome colour.
- **Limestone** (#f7f6f2): cards, the sticky nav pill, the prose code chip, and the mobile menu panel.
- **Obsidian** (#070607): running text, display headings, borders, and the dotted rules; also the closing band's surface.
- **Chalk** (#ffffff): inverted text on the Obsidian band, and the outlined action that sits there. Never on Ember — Obsidian text on Ember is the pairing (6.06:1).

### Named Rules

**The Three-Tone Rule.** Chroma is rationed to Ember (with its Ember Ink text weight), Plasma Violet, and Sulfur. A fourth hue is a different world, not a new token.

**The Ember Ink Rule.** Ember is a fill colour. The moment Ember would become text on Pumice or Limestone, it is Ember Ink. Ember keeps the fill, the dot, the rule, the markers, the focus ring, and the selection.

## Typography

**Display Font:** PP Neue Corp Compact (with Bebas Neue, then Anton as the documented substitutes; ui-sans-serif after that)
**Body Font:** DM Sans (with ui-sans-serif, system-ui fallback)
**Label Font:** System sans-serif at 12px only

**Character:** An ultrabold industrial compressed face against a single medium-weight humanist sans. The contrast is weight and width, never italic-versus-roman: the system contains no italics at all. Display type is set uppercase with positive tracking (+0.02em) so heavy strokes never collide.

### Hierarchy

- **Display** (400, 189px, 0.94, +0.02em): the largest opening claim, and the 404 numeral. One per surface, at most.
- **Headline** (400, 48px, 1.0 at the section step; 80px for a lead Project title and the closing ask; 96px available): every page and section heading on the home page, the Projects Index title, and a Case Study title.
- **Title** (400, 32px, 1.0): a Project title inside a specimen row.
- **Subheading** (400, 26px, 1.2): a credited Case Study title beside an employment role, and a pull quote inside prose.
- **Body** (500, 18px, 1.6 at 768px and up; 16px / 1.55 below): running copy, summaries, and action labels. Held to a measure token — 40rem for prose, 36rem for an evidence column, 46ch for a lede.
- **Body small** (500, 14px, 1.4): metadata — a year, a stack name, a tag, a date.
- **Label** (400, 12px, 1.2, uppercase): micro-labels only — "On this page", "Previous", "Next", "By year", "2 projects", a Case Study fact label.

### Named Rules

**The Architectural Scale Rule.** Display type lives at 26px or above. A heading below 26px is body copy in the wrong face; a heading above 189px is a crop, not a heading.

**The Medium-Only Rule.** DM Sans is set at 500 and only 500. Regular disappears against the ultrabold display face; Bold competes with it.

**The Positive Tracking Rule.** Display type keeps +0.02em (0.64px at 32px, ~3.78px at 189px). Negative tracking closes the counters of this particular face.

## Layout

**Spatial model.** One capped column: `page-shell` is 1280px maximum with a 24px gutter, and every page block lands on that line. Density is comfortable; blocks are generous, and nothing is nested more than one surface deep.

**The rhythm is five roles, shared by all four surfaces.** They are CSS classes, so a change lands everywhere at once:

| Role   | Mobile | From 768px | What it separates                                               |
| ------ | ------ | ---------- | --------------------------------------------------------------- |
| Gutter | 24px   | 24px       | Every page block's edge; the nav pill bleeds 12px below 768px   |
| Block  | 40px   | 56px       | A block's own breathing (hero, section, band, footer)           |
| Break  | 40px   | 56px       | A major group inside one block (lead image, prose, reading nav) |
| Head   | 32px   | 40px       | A heading from the content it introduces                        |
| Gap    | 24px   | 32px       | Sibling groups — a list of cards, a lede from its rule          |

**Breakpoints.** 640px the hero splits and the hero rail becomes a row; 768px block spacing, card padding (24px → 40px), nav gutter and prose reading step all step up; 1024px the employment entry gains its identity rail; 1120px the Case Study reading frame becomes three tracks (contents rail, 40rem reading column, balancing track) with the rail sticky at 104px + 24px; 1280px the nav links come out from behind the trigger. The 360px floor is the design's real mobile test: no horizontal scroll on any surface.

**The sticky nav owns 104px** (`--nav-height`) of the top of the viewport. Section anchors subtract the block padding they already carry; prose headings clear the whole band.

**Measures.** Running text never spans the page: `--measure-prose` 40rem (the Case Study reading column and its in-body figures), `--measure-summary` 36rem (the evidence column in a Work or employment row), `--measure-lede` 46ch (a wide statement paragraph), `--measure-header` 52rem (the centred Case Study masthead).

## Elevation & Depth

**The system is flat, by law.** There is no `box-shadow` anywhere — not on cards, not on the sticky nav, not on hover. Depth is conveyed three ways: tonal layering (Pumice canvas → Limestone card → Ember or Obsidian band), 1.5px dotted Obsidian rules that articulate the joins, and the halftone screen, which is the only "textured" surface and belongs to the brand rather than to any elevation.

Hover raises nothing: it changes colour (150ms) or moves content 4px (an arrow, a 1.03 thumbnail lean). Anything that would need a shadow to read as floating is instead given a surface.

A press is the only other answer the pointer gets: a pill gives 3% under the finger (130ms) and releases on its own when the pointer leaves. Anything already on screen that travels — the arrow's 4px step, the chevron turning over, the collapsed nav's panel arriving under its trigger — takes the symmetric curve; entrances keep the soft ease-out. The panel opens in 200ms and returns in 160ms, because an exit is derived at 80% of its entrance rather than restated. The closed nav's two marks cross over in one cell instead of cutting.

### Named Rules

**The Flat-By-Law Rule.** If a composition needs a shadow to separate two surfaces, the surfaces are wrong. Reach for tone, a dotted rule, or a band.

## Shapes

**Pills and slabs.** Two silhouettes carry the system: the full pill (800px radius) for anything clickable or stateful — buttons, tags, the nav container, nav items, the active dot, timeline dots — and the 40px-radius slab for cards, media, and bands. Media smaller than a card steps down to 16px so it does not round into a blob.

**Rules are dotted and 1.5px.** Dotted, not dashed, not solid: it is the system's most repeated signature, used as a row's top edge, a chapter divider, a spine, a pull-quote edge, and the rule under a heading.

**Borders are declared, never one-sided on a rounded box.** A quiet pill carries a 1.5px Obsidian border that turns Ember Ink on hover; a filled pill declares the same 1.5px border in its own fill colour so paired actions are never a pixel apart.

The scale also declares 20px (`medium`) and 100px (`inputs`) radii; no surface uses either yet. Anything that is a control gets 800px regardless.

### Named Rules

**The Pill-Or-Slab Rule.** If it is clicked, it is a pill. If it holds content, it is a 40px slab. There is no third shape, and no rectangle with a small radius standing in for either.

## Components

Every action on the site wears one recipe: 800px radius, 12px/24px padding, DM Sans 500 at 16px, a 1.5px border, and a 150ms colour transition. Variants differ only in colour assignment.

### Buttons

- **Shape:** full pill (800px), 1.5px border declared on every variant.
- **Primary:** Ember fill, Obsidian label. Hover inverts to Obsidian fill with Chalk label.
- **Quiet:** transparent with an Obsidian border and label. Hover turns both border and label Ember Ink.
- **Dark (on the Obsidian band):** transparent with a Chalk border and label. Hover turns both Ember.
- **Disabled:** keeps its full size, fill, and border, and fades only the label, so it still reads as the page's action without pretending to be usable. Not focusable.
- **Sizing:** the caller decides width — content-width from 640px up, full-width below it, so a CTA stays level at the 360px floor.

### Chips

- **Style:** Sulfur pill, Obsidian text, 14px, 4px/12px padding, no border. Used only for a build kind ("Web App", "Digital Signage") or an engagement type ("Freelance", "Full-time").
- **State:** no interactive state. A chip is information, never a filter.

### Cards / Containers

- **Corner style:** 40px.
- **Background:** Limestone on Pumice. The lead Project card, the pinned content card, and the mobile nav panel are the only limestone slabs.
- **Padding:** 24px below 768px, 40px above.
- **Border/shadow:** none. Separation is the tone shift, full stop.
- **Bands:** two full-bleed surfaces — Ember (the working-style block) and Obsidian (the closing ask) — painted as an absolutely positioned layer beneath the content so they can be poured in on entry.

### Navigation

- **Style:** a sticky Limestone pill (800px, 12px padding, 1280px max width) floating on the page canvas with no header background, so content scrolls behind it.
- **Typography:** wordmark and links in DM Sans 500 at 16px, 9px gaps between links.
- **Active state:** the section being read lights an 8px Ember dot inside its link. The dot's slot is always held so nothing shifts.
- **Mobile:** below 1280px the links collapse behind a 44px trigger with a 20px stroke glyph; the panel drops below the pill as a 40px-radius Limestone slab.

### Halftone Media (signature)

The brand's only self-made image: a 1.5px Ember dot on a 10px grid, over a 45° Plasma Violet → Ember gradient, in a 40px-radius block. It is the hero artwork, the Case Study lead image, and every Project thumbnail while real screenshots are absent. It is also the one element the motion grammar "prints" (dot grid tightening from 24px to 10px, 900ms).

### Specimen Row (signature)

The Projects Index unit, reused by the home page's Work list: a halftone thumbnail, a display face title, a Sulfur kind pill in a fixed column, and a mark-and-name stack list on the same baseline — four facts per row, each in its own zone, divided from the row above by a dotted top rule. On the index the row opens as a native `<details>`; on the home page the whole row is the link to the Case Study.

### Employment Timeline (signature)

One 1.5px dotted Obsidian spine down the list, a 12px Ember dot per role landing 1px below the date's first line, the dates and role on an identity rail, and outcomes plus credited Case Studies in the reading column. The spine draws itself from the first dot (900ms) and each dot lands a beat behind its entry.

## Do's and Don'ts

### Do:

- **Do** use PP Neue Corp Compact at 48px or larger for any heading that needs to feel structural; below 40px the ultrabold weight overwhelms and loses its industrial character.
- **Do** apply 40px border-radius to all cards, content blocks, and non-pill buttons as the default surface radius.
- **Do** use 800px border-radius (full pill) for all buttons, tags, nav containers, and small interactive elements.
- **Do** set primary CTAs to Ember (#fc5000) with Obsidian (#070607) text, at 12px/24px padding — never rectangular, always pill-shaped.
- **Do** keep body text at DM Sans 500. Never drop to Regular, which reads anemic against the ultrabold display type.
- **Do** use the halftone dot pattern (Ember dots on Plasma Violet) as the hero and signature treatment; it is the system's most recognizable motif.
- **Do** layer surfaces by colour contrast (Pumice canvas → Limestone cards → Ember features) rather than shadows or borders.
- **Do** theme the browser's own surfaces from the palette: a 2px Ember focus ring with a 2px offset, Ember selection behind Obsidian text, and a scrollbar mixed from Obsidian into Pumice.
- **Do** hold every paragraph to its measure token — 40rem prose, 36rem evidence column, 46ch lede — instead of inventing a cap per block.
- **Do** balance headings and pretty-set paragraphs (`text-wrap: balance` / `pretty`) so no last line is stranded on one word.

### Don't:

- **Don't** add drop shadows to any element. The system is intentionally flat; shadows would undermine the paper-like warmth.
- **Don't** use rectangular or low-radius buttons; the pill treatment is non-negotiable.
- **Don't** introduce accent colours beyond Ember, Plasma Violet, and Sulfur. The palette is deliberately constrained to three chromatic tones.
- **Don't** use Regular or Bold weights of DM Sans for body copy. Medium (500) is the only correct weight.
- **Don't** set headings below 26px or above 189px. The display type only works at architectural scale.
- **Don't** use Plasma Violet for buttons or controls; it is reserved for the halftone gradient base.
- **Don't** apply negative letter-spacing to PP Neue Corp Compact; the +0.02em positive tracking prevents stroke collision at display sizes.
- **Don't** set text in Ember (#fc5000) on Pumice or Limestone — 2.57:1 and 3.09:1. Ember Ink (#b23500) is the accent's text weight and clears AA on both. Ember stays the fill, the dot, the rule, and the selection colour.
- **Don't** put Chalk text on Ember; Obsidian on Ember is the pairing the primary action already uses.
- **Don't** use monospace outside code, identifiers, and numeric data, or italics anywhere — the system has neither in its voice.
