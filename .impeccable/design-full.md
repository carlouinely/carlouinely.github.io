# Caldera — Style Reference

> forge fire on warm limestone. The canvas is raw warm plaster, and every orange element reads as glowing embers pressed into the surface.

**Theme:** light

Source measurements are normalized; roles and recommendations are interpreted. Font summary lists are independent, not paired by position. HTML examples are reconstructions, not source components.

Caldera runs on a warm limestone canvas flooded with molten orange. The interface is flat and unshadowed, letting ultrabold compressed type at near-architectural scale (up to 189px) carry all structural weight. A single vivid orange (#fc5000) acts as the only aggressive chromatic accent against monochrome warm grays, with a violet plasma reserved for the hero halftone and a sulfur yellow for tags. The visual language is volcanic: condensed heavy letterforms, halftone dot patterns, 40px radii on cards and buttons, and 800px pill controls — heat contained within a soft, paper-like surface.

The Tailwind v4 theme implementing these tokens lives in `src/styles.css`.

## Tokens — Colors

| Name          | Value     | Token                   | Role                                                                                                                                                                                                            |
| ------------- | --------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ember         | `#fc5000` | `--color-ember`         | Primary action buttons, featured stat cards, key visual highlights — the only aggressive chromatic accent; its vivid saturation against warm grays creates urgency without needing supporting decorative weight |
| Ember Ink     | `#b23500` | `--color-ember-ink`     | The same Ember where it has to be read rather than seen: hover labels, hover borders, and link hover in running text on Pumice or Limestone. Text-weight only, never a fill — see the contrast floor below      |
| Plasma Violet | `#524ae9` | `--color-plasma-violet` | Hero halftone gradient base, single secondary card surface — appears almost exclusively in the hero dot pattern and one standout card; never used for controls                                                  |
| Sulfur        | `#f5f28e` | `--color-sulfur`        | Tag and category badge backgrounds, small highlight washes — the soft yellow that labels blog post categories and program announcements                                                                         |
| Limestone     | `#f7f6f2` | `--color-limestone`     | Card surfaces, content block backgrounds, secondary button fills — the lighter warm off-white that lifts elements off the page canvas                                                                           |
| Pumice        | `#e2e2df` | `--color-pumice`        | Page canvas, dominant background — the warm medium-gray that grounds every section; slightly darker than card surfaces to create subtle figure/ground separation without shadows                                |
| Obsidian      | `#070607` | `--color-obsidian`      | Primary text, headings, link text, button borders — near-black with a barely-warm cast matching the canvas warmth                                                                                               |
| Chalk         | `#ffffff` | `--color-chalk`         | Dark-section text, input text on dark backgrounds, high-contrast overlays — pure white used only where maximum contrast against dark surfaces is required                                                       |

## Tokens — Typography

### PP Neue Corp Compact

All headings and display text. A custom condensed ultrabold face that gives headlines an industrial, sign-painted weight. The 189px display size in the hero is the signature — compressed, almost structural rather than typographic. Feature settings "ss06" and "ss10" activate alternate letterforms and spacing for a more aggressive condensed rhythm. Positive tracking (+0.02em) is unusual for display sizes and keeps the heavy strokes from feeling claustrophobic at 80–189px. · `--font-pp-neue-corp-compact`

- **Substitute:** Bebas Neue, Anton, Druk Wide Bold
- **Weights:** 400 (Ultrabold cut)
- **Sizes:** 26px, 32px, 40px, 48px, 56px, 64px, 80px, 96px, 189px
- **Line height:** 0.94–1.20
- **Letter spacing:** 0.64px at 32px (0.02em), scaling proportionally to ~3.78px at display 189px
- **OpenType features:** `"ss06", "ss10"`
- **Role:** All headings and display text. A custom condensed ultrabold face that gives headlines an industrial, sign-painted weight. The 189px display size in the hero is the signature — compressed, almost structural rather than typographic. Feature settings "ss06" and "ss10" activate alternate letterforms and spacing for a more aggressive condensed rhythm. Positive tracking (+0.02em) is unusual for display sizes and keeps the heavy strokes from feeling claustrophobic at 80–189px.

### DM Sans

Body copy, nav links, button labels, supporting headings up to 30px. Medium weight throughout is deliberate — Regular would feel too thin against the ultrabold display type, and Bold would compete with it. DM Sans provides a humanist, slightly geometric counterpoint to the industrial display face. · `--font-dm-sans`

- **Substitute:** Inter, Manrope
- **Weights:** 500 (Medium only — never Regular or Bold)
- **Sizes:** 14px, 16px, 18px, 30px
- **Line height:** 1.40–1.60
- **Role:** Body copy, nav links, button labels, supporting headings up to 30px. Medium weight throughout is deliberate — Regular would feel too thin against the ultrabold display type, and Bold would compete with it. DM Sans provides a humanist, slightly geometric counterpoint to the industrial display face. Running copy takes the 18px reading step from 768px up, so the page never descends from display type straight into 16px body.

### System sans-serif

Micro-labels and development-only Placeholder captions. Only used at 12px where a label sits apart from the running text. · `--font-system-sans-serif`

- **Weights:** 400
- **Sizes:** 12px
- **Line height:** 1.20
- **Role:** Micro-labels ("On this page", "Previous", "Next") and the development-only caption that marks a Placeholder. Anything a visitor reads for meaning, including the copyright line, stays in DM Sans.

### Type Scale

| Role        | Family | Weight | Size  | Line Height | Letter Spacing | Token                |
| ----------- | ------ | ------ | ----- | ----------- | -------------- | -------------------- |
| caption     | —      | —      | 12px  | 1.2         | —              | `--text-caption`     |
| body-sm     | —      | —      | 14px  | 1.4         | —              | `--text-body-sm`     |
| body        | —      | —      | 16px  | 1.55        | —              | `--text-body`        |
| body-lg     | —      | —      | 18px  | 1.6         | —              | `--text-body-lg`     |
| subheading  | —      | —      | 26px  | 1.2         | —              | `--text-subheading`  |
| heading-sm  | —      | —      | 30px  | 1.5         | —              | `--text-heading-sm`  |
| heading     | —      | —      | 32px  | 1           | 0.64px         | `--text-heading`     |
| heading-lg  | —      | —      | 48px  | 1           | —              | `--text-heading-lg`  |
| heading-2xl | —      | —      | 80px  | 1.1         | —              | `--text-heading-2xl` |
| heading-3xl | —      | —      | 96px  | 0.95        | —              | `--text-heading-3xl` |
| display     | —      | —      | 189px | 0.94        | —              | `--text-display`     |

## Tokens — Spacing & Shapes

**Density:** comfortable

### Spacing Scale

| Name | Value | Token          |
| ---- | ----- | -------------- |
| 4    | 4px   | `--spacing-4`  |
| 8    | 8px   | `--spacing-8`  |
| 9    | 9px   | `--spacing-9`  |
| 10   | 10px  | `--spacing-10` |
| 12   | 12px  | `--spacing-12` |
| 16   | 16px  | `--spacing-16` |
| 18   | 18px  | `--spacing-18` |
| 20   | 20px  | `--spacing-20` |
| 24   | 24px  | `--spacing-24` |
| 32   | 32px  | `--spacing-32` |
| 40   | 40px  | `--spacing-40` |
| 48   | 48px  | `--spacing-48` |
| 56   | 56px  | `--spacing-56` |
| 64   | 64px  | `--spacing-64` |
| 80   | 80px  | `--spacing-80` |
| 92   | 92px  | `--spacing-92` |

### Border Radius

| Element | Value | Token             |
| ------- | ----- | ----------------- |
| cards   | 40px  | `--radius-cards`  |
| pills   | 800px | `--radius-pills`  |
| small   | 16px  | `--radius-small`  |
| inputs  | 100px | `--radius-inputs` |
| medium  | 20px  | `--radius-medium` |

Buttons are always pills, so they carry `--radius-pills` and there is no separate button radius.

### Layout

The page rhythm is five roles, and every surface builds from them: the home page, the Projects Index, each Case Study, and the Not Found page. They live in `src/styles.css` as `page-shell`, `page-block`, `page-break`, `page-head`, `page-gap`, and `page-stack`, so a change lands on all four surfaces at once.

| Role    | Mobile | From 768px | What it separates                                                                                                                                                                                          |
| ------- | ------ | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gutter  | 24px   | 24px       | Every page block's edge, and the footer. The nav pill is chrome: it bleeds 12px on small screens so the wordmark and the trigger fit on one row, and returns to the gutter from 768px up.                  |
| Block   | 40px   | 56px       | A block's own breathing above and below its content: the hero, every home section, both bands, the Projects Index main, a Case Study main, and the footer. Adjacent blocks therefore meet at 80px / 112px. |
| Break   | 40px   | 56px       | A major group inside one block: a Case Study's lead image, its contents list, its prose, and its reading navigation.                                                                                       |
| Heading | 32px   | 40px       | A page or section heading from the content it introduces: a home section heading from its first block, the Projects Index title from its description, a Case Study title from its summary.                 |
| Group   | 24px   | 32px       | Sibling groups inside one block: a list of cards or rows, an intro paragraph from the list under it.                                                                                                       |

- **Page max-width:** 1280px (`--container-page`)
- **Sticky nav band:** `--nav-height` (104px) is the pill's own band measured off the rendered header, since the pill's height follows its content. A section's anchor target lands at that height less the block padding the section already carries, so its heading sits under the pill rather than behind it; a Case Study heading, which carries no such padding, clears the full height.
- **Section head:** every home section opens with its heading on the gutter, and what sits beside that heading follows from what the section has. About me sets its lede in the column beside the heading from 768px up, so a section with one paragraph keeps the page's compact head rhythm instead of running a lone column under the heading. Things I've built puts its action there instead, and the closing block puts its address there, on the baseline of the ask it answers. The heading itself never leaves the gutter line, which is what holds the six sections together as one page.
- **Heading scale:** section headings run at 48px (`heading-lg`); the home page's closing "Let's talk" steps up to 80px (`heading-2xl`) from 768px, because that block is where the page stops being a document and becomes an ask, and it answers the hero rather than the sections above it. A lead Project title carries the same 80px as the closing. Nothing else on the home page competes with those two.
- **Reading measure:** 40rem (`--measure-prose`). One column, because the Case Study's running text, its in-body figures, and its closing navigation all answer to it. Three more measures are named rather than re-invented per block: `--measure-header` (52rem) for the centred Case Study masthead, `--measure-lede` (46ch) for a wide statement paragraph such as the About lede and the closing ask, and `--measure-summary` (36rem) for the evidence column inside a wide Work or employment row.
- **Case Study masthead:** the title and its summary sit centred as one statement at the reading measure, then the Project's facts run along the page's dotted rule in labelled cells: Type, Year, Client, and Stack. The cells flex to share the article width, so a Project with no Client closes its gap instead of leaving a hole, and the stack takes the wider share because a tool list wraps. The label is a 12px system-sans micro-label above a DM Sans value at the body step, and the tag keeps its Sulfur pill as the Type value, so the masthead's one accent sits inside the spec rather than floating above the title. The stack reaches the article here; the home page's Work preview and the Projects Index each carry the same list at their own step.
- **Card padding:** 40px from 768px up, 24px below it. Inside a card or a row, gaps stay on the 16px and 8px steps.
- **Hierarchy:** the scale steps down from block (40px / 56px) to heading (32px / 40px) to group (24px / 32px), so a heading always sits closer to the content it introduces than to the block above it.

The Case Study's body is the one block with a frame of its own, because it answers to a reader following paragraphs rather than to the page grid. From 1120px up that frame is three tracks: the contents rail, the reading column, and a trailing track that holds the reading column on the page's own centre line instead of letting the rail push it off. The rail sticks for the length of the article, so the section list is still in reach halfway down. Below that width the frame stacks and the contents read as the group above the prose. Everything inside the body takes the reading measure, so an in-body figure sits in the column with the paragraphs; the lead image is the one block that spans the article, which is what makes it read as the lead.

## Components

### Primary CTA Button

**Role:** Main conversion action

Filled Ember (#fc5000) with Obsidian (#070607) text. 800px border-radius (full pill). Padding 12px vertical, 24px horizontal. DM Sans 500 weight at 16px. No shadow. The pill shape is the most distinctive control shape in the system — never rectangular. Every action on the site, in the nav, the hero, and the dark contact strip alike, wears this one recipe and the 1.5px border it shares with the secondary, so paired actions are always the same size. Hover inverts it to Obsidian with Chalk text.

### Secondary Pill Button

**Role:** Alternative action or paired CTA

Transparent background, 1.5px Obsidian (#070607) border, Obsidian text. 800px border-radius, the same pill as the primary. Padding 12px vertical, 24px horizontal, and the same 1.5px border, so a row pairing it with the primary CTA stays level instead of stepping in height and shape. DM Sans 500 at 16px. Border style is solid here, not dotted. Hover shifts the border and the label to Ember. Sits beside the primary CTA as the quieter counterpart.

### Dark Surface Action Pill

**Role:** The outlined action on the footer, the site's only dark surface

Transparent background, 1.5px Chalk (#ffffff) border, Chalk text, 800px border-radius, and the same padding and label size as the other pills. The secondary pill inverted: the outline is Chalk where the light surfaces draw it in Obsidian, so the action keeps the same weight against Obsidian instead of disappearing into it. Hover shifts the border and the label to Ember. Carries the footer's address, so it is also the one control on the site whose label is the destination rather than a verb.

### Outlined Ghost Link

**Role:** Low-emphasis text link or nav item

Transparent background, no visible border, Obsidian text. 800px pill radius. Padding 0 vertical, 12px horizontal. DM Sans 500 at 16px. Used for nav items and inline links — relies on color and position rather than container weight.

### Stat Feature Card

**Role:** Highlight key metrics (TVL, transactions, etc.)

Ember (#fc5000) solid background, Chalk (#ffffff) text. 40px border-radius. Padding 40px on all sides. No shadow. The large metric number uses PP Neue Corp Compact at 80px+; the label above uses DM Sans 500 at 14–16px. These cards are the system's most visually dominant elements after the hero.

### Content Card

**Role:** Blog posts, announcements, program entries

Limestone (#f7f6f2) background, no border, no shadow. 40px border-radius. Padding 40px all sides. Contains a category tag, headline (PP Neue Corp Compact 26–32px in Obsidian), and date metadata. The image area at the top can be a halftone or solid Ember block.

### Project Preview

**Role:** A Highlight in the home page's "Things I've built" section, as the lead card or a supporting row

Every Highlight carries the same four facts in the same order: the Category Tag Badge and year, the title, the summary, and the Stack List, so the section is evidence of what shipped rather than a list of names. The lead Highlight is the section's one card: a Limestone surface at the card padding, the text column holding the kind and year, the display title (48px, stepping to 80px from 1024px), the summary, and the stack behind the dotted rule the Case Study masthead uses, while the thumbnail takes the other column at 16:9. The supporting Highlights are specimen rows on the Pumice canvas, divided from each other by the page's dotted rule, with the thumbnail in a small-radius 4:3 chip, the title and its kind in the identity column, and the summary and stack in the evidence column. The row's stack is what lets a visitor keyword-match the tools without opening the Case Study.

### Case Study Facts

**Role:** The Project's metadata in a Case Study masthead, under the title and summary

No surface of its own: a 1.5px dotted Obsidian rule opens the row, then each fact is a labelled cell with a 12px system-sans micro-label in Obsidian above a DM Sans 500 value at the body step. Cells flex to share the article width, with the stack taking the wider share; a Project with no `credit` renders no Client cell, so the row never carries an empty slot. The Type cell's value is the Category Tag Badge itself, which keeps the masthead's one Sulfur accent inside the spec. The row is the article's spec sheet: it replaced a run-on meta line that trailed the title, and it is where a stack appears on a Case Study at all.

### Stack List

**Role:** The tools a Project was built with, on the home page's Work preview, the Projects Index row, a Case Study's facts, and a role's credited Case Studies on the employment timeline

A wrapping row of tool names in DM Sans at the caller's step, each with its monochrome mark at 1.25em beside it. The mark is decorative and the name carries the meaning, so a tool with no mark of its own (AI/LLM, MySQL, WooCommerce) still reads and a new tool never needs an icon to ship. Every surface renders the same list, which is what keeps one stack reading the same way wherever a visitor meets it.

### Timeline Entry

**Role:** One employment role in the home page's "Where I've worked" timeline

No surface of its own. A 12px Ember dot sits on a 1.5px dotted Obsidian spine in a 12px left rail, and the date in DM Sans at 14px opens the entry beside the dot it marks. The role, employer, and engagement tag (Sulfur pill) then hold a 17rem rail sized to the role it carries, while the summary and its outcome bullets take the 18px reading step in the column beside it, capped at a 36rem measure. The rail rather than a fraction is what keeps a title and the proof beside it from being separated by a handspan of empty page, and the outcomes are marked in the same Ember as the spine, at the list's own small step, so they read as the entry's evidence rather than a document list. The rail and the outcomes only split from the large breakpoint up; below it the entry stacks and each keeps its measure. Nothing separates two entries but the group rhythm: the spine runs through the gap, so the roles read as one continuous history rather than a stack of boxes.

Each entry then closes on the Case Studies that role produced: the Projects whose `credit` names the employer, under a 12px system-sans micro-label and opened by the dotted rule the way a lead Project's stack is. Every row carries the Project's title, its year, and its stack, and links into the Case Study, so the employment history is where a visitor keyword-matches the tools against a payroll rather than a hobby. A role with nothing in the catalogue ends where its outcomes do rather than promising evidence it cannot show.

### Plasma Hero Card

**Role:** Single standout content surface

Plasma Violet (#524ae9) background with white halftone dot pattern overlay. 40px border-radius. Used sparingly — appears once as a signature visual anchor. No shadow.

### Category Tag Badge

**Role:** Label blog posts and announcements

Sulfur (#f5f28e) background, Obsidian (#070607) text. Pill shape (800px radius). DM Sans 500 at 14px. Padding approximately 3–4px vertical, 8–10px horizontal. Small, bright, and functionally pure — the only yellow element in the system.

### Navigation Bar

**Role:** Top-level site navigation, and the section being read

Pumice (#e2e2df) page background continues through: the sticky header carries no surface of its own, so the pill floats on the page and content scrolls behind it, disappearing only where the pill itself covers it instead of being cut at an invisible band around it. Nav items are Obsidian text in DM Sans 500 at 16px, separated by 9px gaps. The entire nav row sits inside a Limestone (#f7f6f2) pill container with 800px radius — a signature element. The wordmark sits left and the section links right, and below the extra-large breakpoint the links collapse behind a 44px trigger carrying the same 20px menu glyph as every other control. The nav carries no action and no profile link: the page's one action lives in the hero, and the profiles live once under About, so the chrome stays to wayfinding.

The pill sticks to the top of the viewport for the whole scroll, and the section being read wears the employment timeline's Ember dot ahead of its label, with the slot always held so the row never shifts as the dot moves; the link carries `aria-current="location"`. It is not decoration: a page four thousand pixels long needs a place in it.

Because the pill is sticky, a section a nav link jumps to lands below it rather than under it: `--nav-height` is the pill's own band, and `scroll-margin-top` on a section is that height less the block padding the section already carries. Prose headings, which have no such padding above them, clear the whole height.

### Social Links

**Role:** The owner's address and profiles, gathered under About and repeated in the footer

One quiet row, no surface and no container: each link is a small monochrome mark beside its name in DM Sans 500 at 16px, Obsidian on the light surfaces and Chalk on the footer, shifting to Ember Ink on the light surfaces and Ember on the dark one — #fc5000 is a fill colour and reads at 2.57:1 as text on Pumice, while #b23500 reads at 4.76:1. Every mark fills its own box and sits at 1.25em, so it follows the label's size instead of staying a fixed 20px; the address mark is solid, because an outline envelope read a step lighter than the two brand marks beside it. Under About it carries the address and both profiles; the footer repeats the profiles alone, because the closing ask already carries the address. It is deliberately not a row of pills: these are not the page's actions, and the one action a screen offers should stay its loudest control.

### Hero Halftone Block

**Role:** Hero section visual centerpiece

Large rounded rectangle filled with a Plasma Violet (#524ae9) to Ember (#fc5000) gradient overlaid with an orange halftone dot pattern. 40px border-radius. Dimensions are hero-scale: it takes the right-hand column of the claim's row and shares the claim's baseline, so the display type stays at full width and the pair reads as one block. The halftone effect is the system's most distinctive visual signature — pixel-art-like, high-density dot grid that fades to solid orange at the top right.

### Input Field

**Role:** Form input on dark sections

Transparent background, 1.5px Chalk (#ffffff) border. 100px border-radius (pill). Padding 24px vertical, 32px left, 64px right. Chalk text. DM Sans 500. Used in dark/contrast sections only.

### Partner Logo Strip

**Role:** Display ecosystem partners or integrations

Limestone (#f7f6f2) background card, 40px radius, 40px padding. Logos arranged in a single row with consistent height, separated by vertical 1.5px Obsidian dotted dividers. No individual logo containers — flat inline treatment.

### Dotted Divider

**Role:** Section separator and decorative detail

1.5px dotted line in Obsidian (#070607). Used as vertical dividers in nav and partner strips, as the spine of the employment timeline, as a row's own top edge in the Work list and in a role's credited Case Studies, as the rule that opens a lead Project's stack, and occasionally as horizontal section breaks. It draws itself out from its left end wherever it divides something. The dotted (not dashed, not solid) style is a small but consistent signature detail.

### Band Surface

**Role:** The full-bleed surface under the Ember band and the closing block

An absolutely positioned layer covering its section, colored by the same utility class the section used to carry: `bg-ember` for How I work, `bg-obsidian` for the footer. It exists so the surface can be poured in rather than arriving already painted, which means the block itself carries no background and the shell above it must stay positioned. Nothing else uses it, because nothing else on the site is a band.

## Do's and Don'ts

### Do

- Use PP Neue Corp Compact at 48px or larger for any heading that needs to feel structural — below 40px the ultrabold weight overwhelms and loses its industrial character
- Apply 40px border-radius to all cards, content blocks, and non-pill buttons as the default surface radius
- Use 800px border-radius (full pill) for all buttons, tags, nav containers, and small interactive elements
- Set primary CTAs to Ember (#fc5000) with Obsidian (#070607) text, sized at 12px/24px padding — never rectangular, always pill-shaped
- Keep body text at DM Sans 500 (Medium) — never drop to Regular weight, which reads as anemic against the ultrabold display type
- Use the halftone dot pattern (orange dots on violet) as the hero/signature visual treatment — it is the system's most recognizable motif
- Layer surfaces using color contrast (Pumice canvas → Limestone cards → Ember features) rather than shadows or borders
- Theme the browser's own surfaces from the palette: a visible focus ring is a 2px Ember outline with a 2px offset, and selection is Ember behind Obsidian text

### Don't

- Do not add drop shadows to any element — the system is intentionally flat; shadows would undermine the paper-like warmth
- Do not use rectangular (low-radius) buttons — the pill/40px-radius treatment is non-negotiable
- Do not introduce additional accent colors beyond Ember, Plasma Violet, and Sulfur — the palette is deliberately constrained to three chromatic tones
- Do not use Regular or Bold weights of DM Sans for body — Medium (500) is the only correct weight
- Do not set headings below 26px or above 189px — the display type only works at architectural scale
- Do not use Plasma Violet for buttons or controls — it is reserved for the hero halftone and a single accent card
- Do not apply negative letter-spacing to PP Neue Corp Compact — the +0.02em positive tracking is intentional at display sizes to prevent stroke collision
- Do not set text in Ember (#fc5000) on Pumice or Limestone — it measures 2.57:1 and 3.09:1; Ember Ink (#b23500) is the accent's text weight and clears AA on both. Ember stays the fill, the dot, the rule, and the selection colour

## Surfaces

| Level | Name              | Value     | Purpose                                                                          |
| ----- | ----------------- | --------- | -------------------------------------------------------------------------------- |
| 0     | Pumice Canvas     | `#e2e2df` | Page background — warm medium-gray that grounds all content                      |
| 1     | Limestone Surface | `#f7f6f2` | Cards, content blocks, secondary buttons — lighter warm off-white                |
| 2     | Ember Feature     | `#fc5000` | Featured stat cards and emphasis surfaces — the only chromatic surface elevation |
| 3     | Plasma Hero       | `#524ae9` | Hero halftone block — reserved for the homepage hero gradient overlay            |

## Elevation

Deliberately shadowless. The design relies on color contrast (warm gray vs lighter off-white vs vivid orange) and generous 40px corner radii to create surface hierarchy. No element casts a shadow anywhere in the system — the flatness keeps the heavy type and bold orange from feeling overwrought.

## Motion

Motion is restrained and one-shot: it establishes arrival, then gets out of the way. Nothing loops, nothing moves on hover beyond a color, a small lift, or a 4px step, and no route transition animates. Four gestures carry the page, each named for what it says. The claim **prints**. A band **pours** its surface. A dotted rule **draws** out from its left end. A list **cascades** one item at a time. The hero and the two bands are the peaks; every other block stays on the quiet fade underneath, so the page has a cadence instead of one entrance repeated down its length.

- **Hero print.** One rehearsed sequence, about 900ms. Each word of the display claim rises out of the line box that clips it, each one 110ms behind the word before it; the artwork panel wipes in from its left edge at 160ms while its halftone screen tightens from a 24px dot grid to its printed 10px one, settling from a 4% over-scale; the dotted axis rule draws out from the left at 220ms; the meta-and-action rail fades up 16px at 320ms. The claim prints rather than fades, which is the halftone motif read as motion.
- **Band pour.** The Ember band and the closing block are the page's only two full-bleed surfaces, and each pours its surface down from the top edge a visitor meets first, over `--duration-entrance`. The content follows 200ms behind the surface. The surface is a layer under the content rather than the block's own background, which is what lets it be painted on instead of being there already. A band carries no section fade: two entrances on one block read as neither.
- **Rule draw.** Every dotted rule on the page draws out from its left end as the block it divides arrives: the hero axis, the footer rule, the top edge of every row in the Work list, the rule that opens the lead Project's stack, and the rule that opens a role's credited Case Studies. A rule that is a row's own top edge draws from its own layer, so the row under it stays free to move. The employment spine is the vertical case: it grows down from the first dot over 900ms, so the history unwinds rather than snapping into place.
- **Section reveal.** Each remaining section fades up 24px the first time it enters the viewport, then is left alone; a reveal runs once per element, so scrolling back does not replay it. This is the quiet baseline the rules and lists play against, and it carries no stagger of its own.
- **List cascade.** A list that appears as a list steps in one item at a time on a 60ms step capped at six items, with the step published as `--stag` so a mark inside an item lands with the item it belongs to: the How I work passages and the Projects Index rows step up 16px, while the Work section's supporting rows step in 20px from the left, matching the rule that opens each one. Four timeline entries land inside one beat, and each employment dot scales in a beat behind its entry.
- **Hover feedback.** A card or Index-row title shifts to Ember, a Project thumbnail leans in 3%, and an action's arrow steps 4px forward. A card answers the pointer the way its title already does.
- **Easing and duration.** `--ease-reveal` (a soft ease-out) with `--duration-reveal` (600ms) for scroll reveals, `--duration-entrance` (700ms) for the hero, every rule draw, and both band pours, 820ms for the artwork wipe, and 900ms for the employment spine.

Every transition and entrance above sits inside a `prefers-reduced-motion: no-preference` guard, so reduced motion suppresses the animation; discrete state changes such as the chevron flip still land instantly, and hover movement is removed while the color changes stay. The document sets `reveal-enabled` only when a script can reveal the sections again and motion is welcome, so reduced motion and no JavaScript at all both ship the page fully visible and unanimated. A scroll that carries a block past the viewport between observations, as an anchor jump or the End key does, marks it arrived rather than leaving it hidden above the reader.

## Imagery

Imagery is minimal and deliberate. The hero uses an abstract halftone dot pattern (orange dots on a violet-to-orange gradient) rather than photography — it functions as brand artwork, not decoration. Product and announcement cards use either solid Ember blocks or the Plasma Violet halftone as image-area fills, keeping a consistent graphic system. Partner/integration logos are rendered as monochrome marks on light backgrounds. No photography, no 3D renders, no lifestyle imagery anywhere. Icons are one monochrome family in `currentColor`: brand marks (GitHub, LinkedIn, the tool logos) fill their 24-unit box solid, and UI glyphs (arrow, back arrow, chevron, menu, close) are drawn at a 2px stroke. A mark that sits beside a label is sized at 1.25em so it follows the type it belongs to; a standalone row affordance stays at 20px. The visual language is graphic and editorial, not photographic: think poster design, not stock imagery.

## Voice

Copy is casual and plain-spoken, with the register set by the home page's "Things I've built": contractions, short sentences, and a first person that talks to a person rather than a hiring committee. Headings and nav labels follow the same tone, so the type never sounds more formal than the words inside it. Two rules hold everywhere a visitor can read:

- **No em dashes.** Reach for a period, comma, colon, or parentheses instead.
- **Date ranges read "to".** `Mar 2024 to Aug 2025`, never `Mar 2024 – Aug 2025`.

Internal docs (`README.md`, `PLACEHOLDERS.md`, `docs/`) are exempt; this governs visitor-facing copy only.

## Agent Prompt Guide

### Quick Color Reference

- Page background: #e2e2df (Pumice)
- Card/content surface: #f7f6f2 (Limestone)
- Primary text/headings: #070607 (Obsidian)
- Primary action: #fc5000 (filled action)
- Text-weight accent on light surfaces: #b23500 (Ember Ink, hover labels and links)
- Accent: #524ae9 (Plasma Violet) — hero halftone only
- Tag/badge: #f5f28e (Sulfur)
- Input border (dark sections): #ffffff (Chalk)

### Example Component Prompts

1. **Primary Action Button**: #fc5000 background, #070607 text, 800px radius, compact pill padding. Use this filled treatment for the main CTA.

2. **Stat Row**: Four Ember (#fc5000) cards in a row, each 40px radius, 40px padding. Label in DM Sans 500 at 14px, Chalk (#ffffff) text. Metric value in PP Neue Corp Compact at 80px weight 400, Chalk text, line-height 1.1.

3. **Content Card**: Limestone (#f7f6f2) background, 40px radius, 40px padding. Sulfur (#f5f28e) pill tag at top with DM Sans 500 14px Obsidian text, 800px radius. Headline at 32px PP Neue Corp Compact, Obsidian, letter-spacing 0.64px. Date at 14px DM Sans 500, Obsidian.

4. **Dark Input Section**: Obsidian (#070607) background. Chalk (#ffffff) pill input with 100px radius, 24px/32px padding, 1.5px Chalk border. DM Sans 500 16px Chalk text. Submit button: Ember fill, 800px radius, 12px/24px padding.

## Signature Motifs

Four visual signatures define Caldera's identity and should be reused across new pages: (1) The halftone dot pattern — orange dots on a violet-to-orange gradient — is the most recognizable motif. It carries brand artwork and Placeholders at hero scale with 40px radius, and steps down to the small radius only when it fills a compact thumbnail. (2) The 189px display headline — ultrabold compressed type at near-architectural scale, with tight 0.94 line-height, signals the page is a Caldera page. (3) The triple-radius system — 100px for inputs, 40px for cards and content surfaces, 800px for pills — creates a consistent roundness without monotony. (4) The 1.5px dotted Obsidian rule, which draws itself out from its left end as the block it divides arrives. It separates, it labels the employment spine, and it opens every row of the Work list, all with one mark.

## Similar Brands

- **Berachain** — Similar crypto/web3 site language with warm off-white canvas, massive condensed display type, and a single bold accent color dominating featured surfaces
- **Monad** — Matching approach of ultrabold compressed headlines at near-architectural scale, flat no-shadow surfaces, and pill-shaped controls with aggressive border-radius
- **Dymension** — Shared visual DNA of warm neutral canvas, single vivid accent color for CTAs and stat cards, and condensed industrial display typography
- **Blast** — Same flat-design philosophy on warm background, pill buttons in one dominant accent color, and oversized compressed headlines as structural anchors
- **Arbitrum** — Comparable crypto ecosystem site pattern with generous 40px surface radii, warm light canvas, and medium-weight body sans against heavy display type
