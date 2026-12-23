# Portfolio brief: marcolobato.info

Living document. Drop in the repo root. Claude Code reads this at the start of every session.

---

## Positioning

Marco Lobato, staff-level product designer, 12 years.

**The claim:** helps people adopt new technology, especially where reliability is non-negotiable.
**Not the claim:** accessibility specialist, multimodal input specialist. Those are the evidence.

Live targets are wellness and consumer companies plus AI labs. The nearest one names design system
ownership across product, brand, and marketing as a core responsibility.

## Guardrails (apply to every change)

- No em dashes anywhere. Hard rule.
- Never invent or approximate a metric. If a number is not sourced, cut it.
- Keep "delightfully ordinary". It is the throughline and it works.
- Short declarative sentences. No corporate abstraction.
- Edit existing markup. Do not regenerate sections from scratch.
- One item per branch. One branch per session.

## Source of truth

Code is the source of truth. Figma is documentation.

- Change a component's variants, props, or tokens: update `/playground` in the same branch.
- Change a page layout or section structure: batch the Figma update at a milestone, not per commit.
- Never try to sync both directions. That is how the afternoon disappears.

---

## The session loop

Aim for 30 to 45 minutes. One item. Ship it.

1. `git checkout main && git pull && git checkout -b <item-slug>`
2. Tell Claude Code to read this brief and the current markup for the section in question, before
   proposing anything.
3. Make the change. Review in the browser.
4. If a component changed, update `/playground`.
5. Commit, merge, deploy.
6. Log one line in the Change log at the bottom of this file.

**Trigger rule:** every application or interview generates exactly one portfolio item. Thistle
generated the design systems card. Whatever comes next generates the next one. This is how the
site improves without a separate portfolio project competing with the job search.

---

## Backlog, in priority order

### 1. Reframe the Selected Work intro

Current headline: "Multimodal Interaction: Beyond the Touchscreen"

The thesis already exists on the page, at the bottom of the section:

> "My experience is helping people adapt, evolve, and adopt, especially when reliability is
> non-negotiable."

Promote it to the headline. The three supporting bullets stay but reframe what they are evidence of:

- Learnable from first interaction becomes: how people are taught a faster path at the moment it helps
- Automated actions stay visible becomes: how people come to trust a system acting for them
- New inputs are additive becomes: how new capability lands inside an existing mental model

Do NOT rename the three cards. "Learnable Efficiency", "Additive Input", and "Supervision
Patterns" are working.

Cost: copy only. Highest value, lowest risk. Do this first.

### 2. Field Note: designing with coaches

Draft is in `FIELD_NOTES_DRAFTS.md`. No artifacts required, no confidentiality problem. This is
the Motus story in publishable form and it serves every wellness target at once.

### 3. Field Note: PAIR feedback and controls

Draft is in `FIELD_NOTES_DRAFTS.md`. Two existing slides with animations. Frame around authoring
principles and documentation others apply, not around the animations themselves. This is the same
claim as the date picker consolidation. Place them near each other.

### 4. Add a design systems card to Selected Work

The gap. `/playground` is currently a footer link only.

Anchor: date picker consolidation, 73 variants down to 1.

Open questions to resolve before building:
- Existing cards carry channel tags (voice, screen, gesture, camera, gaze). A systems card has no
  channel. Different tag treatment, or break the pattern deliberately?
- Inside Selected Work, or its own short section beneath it?
- Does `/playground` become the case detail or stay separate?

### 5. Field Note: TRMNL plugin

E-ink Boulder Flatirons plugin. Field Note, not a new Prototyping section. One item under a new
heading looks thin, and "rough edges included" is the right register.

The argument: four shades, no motion, no interaction, refresh in minutes. Everything else on the
site is dynamic and multimodal. This is the opposite, which is why it is worth publishing.

Second argument: generative AI with no chat interface. A model writes a line telling you to go
outside and it lands on a physical object on a shelf. That is "delightfully ordinary" made literal.

The Met version to Flatirons version progression is the spine. The first was a display. The second
has a point of view about the person looking at it.

Assets: photograph the physical device in a real setting. Do not screenshot the render.

Scope honestly. A plugin prototype built for yourself. That framing is more charming than inflating it.

### 6. Raise Field Notes

AI Speedbumps and the broken-in denim piece are the most differentiated things on the site and they
sit last. Consider a pointer from higher up, or moving the section above More Projects.

---

## Materials

| Item | For | Status |
|---|---|---|
| Date picker consolidation: before/after visuals, the 73 count, what it unblocked, who adopted it | Item 4 | Needed |
| PAIR Guidebook feedback and controls slides | Item 3 | Have |
| TRMNL device photos in a real setting | Item 5 | Needed |
| Pixel Magnifier 45% battery figure | Existing case study | Unsourced. Source or cut. |
| Resume Drive link | Everything | Verify public in a private window |

---

## Research backing the coaches Field Note

Use these to keep the piece defensible. Cite loosely in prose, do not turn it into a lit review.

**Monitoring works, and the effect is quantified.** Harkin et al. 2016, Psychological Bulletin,
142(2), 198-229. Meta-analysis of 138 experimental studies, N = 19,951. Progress monitoring raised
goal attainment at d+ = 0.40. Effects were larger when the information was physically recorded and
when outcomes were reported or made public.

**Adherence to self-monitoring collapses.** In mobile dietary self-monitoring studies, fewer than
half the sample was still tracking after week 10, across every method tested. Initial adherence is
driven by novelty and tailored feedback and fades as perceived benefit drops.

**The plateau is a calibration problem, not a motivation problem.** Untrained women given free
choice did not self-select an intensity sufficient to stimulate meaningful strength or hypertrophy
gains, and lifted lighter with lower perceived exertion than under a prescribed protocol (Focht,
J Strength Cond Res, 2007). A scoping review found self-selected loads averaged around 53% of 1RM,
which may be too light for optimal strength development.

**Do not claim a three-week trigger.** No support found for a fixed calendar interval. Progression
in the literature is autoregulated off performance. Say "progress when the signal says so."

---

## Change log

Append one line per merged item. Date, branch, what changed.


2026-09-08 | reframe-selected-work-intro | Item 1 done. Promoted the adoption claim to the Selected
Work headline, reframed the three bullets from design properties to how adoption happens, added a
sentence naming new technology as the channel rather than the claim, and changed the prescriptive
"Adoption comes down to three things" to the experiential "Three things I have seen make that
happen". Added text-wrap: balance to .area-heading so long headlines break evenly.

2026-09-08 | design-systems-card | Item 4 done. Added a fourth WorkCard, Accessible Date Picker,
Material Design, linking to the locked ds-a11y-program case study. Added an optional href prop to
WorkCard so the back of a card can link out, plus keyboard/screen reader/switch channel types sharing
one token colour. Fixed the channel strip clipping long labels (now wraps). Unified the whole
Selected Work section for four projects: added the systems layer to the intro, a fourth bullet about
shared patterns, and updated every "three projects" count. NOTE: the brief's "73 variants down to 1"
is not what the case study says. The sourced figure is 34 of 73 pickers adopted it, and it is
deliberately NOT published on the card.

2026-09-08 | tighten-selected-work | Skimmability pass. Deleted the closing paragraph after the
cards (47 words): it stacked three transitions, made an unsourced LLM claim, and duplicated both the
bridge paragraph and the More Projects intro below it. Halved the four bullets, which were restating
the four card pattern labels in prose. Section went from 287 words to 204. Still open for a design
pass: .work-desc is 72ch while the rest of the site is 65ch, bolding the bullet ledes, and making
the card flip affordance clearer than 12px "Tap for details".

2026-09-08 | measure-65ch | Narrowed the homepage prose measure from 72ch to 65ch. NOTE: 72ch was
the homepage convention across four rules (.work-desc, .work-desc-list, .expertise-desc, .now-text),
not a Selected Work anomaly, so all four changed together. Changing one alone would have made that
section wrap differently from its neighbours. Selected Work now matches the 65ch used for article
prose site-wide.

2026-09-08 | bold-bullet-ledes | Restructured the four bullets to front-load the distinctive phrase
and bolded it, giving a skimmer four anchors instead of four sentences. Bolding the original openings
would have emphasised "People", which started three of four. Also reworded "the same intent model" on
the Camera Switch card: intent model is a term of art in NLU and read as an AI model on this page.
Grepped the rest of the site for the same trap. "Mental model" reads fine because "mental"
disambiguates, and every other hit means a device, business, or 3D model.

2026-09-08 | flip-affordance-copy | Card hints now read "Flip for details" and "Flip back", replacing
"Tap for details" and "Tap to return". "Tap" is wrong on desktop, where portfolios actually get
reviewed, and "details" implied navigation when the card rotates in place. "Flip" is device-neutral
and names the real mechanic. NOTE: this is the copy half only. The card still does not LOOK turnable
before you read 12px of text. A visual cue is still open.

STYLE NOTE for future copy: Marco's preferred voice is plain declarative sentences with a human
subject. "People trust automation they can watch", not "Automation you can watch, so people can trust
it." Complete clauses, one idea per breath, verbs carrying the meaning. Do not convert his sentences
into bolded noun-phrase labels. A reverted attempt is in git history at fb2ed5a.

2026-09-08 | card-flip-affordance | Reworked the WorkCard interaction model after a /design-critique.
Both controls now sit together top-right, magnifier then rotate glyph, with flip rightmost so it
stays put when the card turns and the magnifier disappears. Removed the back face's expand button:
the lightbox only renders the thumbnail plus a one-line caption, which is LESS than the case detail
already on that face, so "expand" returned less than it promised. Replaced the navigation chevron
with a rotate glyph and the fullscreen glyph with a magnifier-and-plus, since the thumbnail is
object-fit: contain and the old icon had no clear referent. Deleted the "Flip for details" and "Flip
back" hint text: an interaction that needs a sentence to explain it is under-designed, and the glyph
is visible at rest so it works on touch. Tooltips and aria-labels cover the gap.

A11y fixes in the same pass: the card was a <div> with a click handler and could not be operated by
keyboard AT ALL. Real <button>s now, with a focus ring. The ring uses box-shadow, NOT outline,
because these buttons sit inside a preserve-3d context where each face composites as its own layer
and outlines fail to paint. The dark-mode ring lives in global.css at (0,4,x) specificity because the
dark override for .work-card__btn sets box-shadow and a scoped rule cannot beat it. Whichever face is
turned away is now marked inert so nobody tabs into invisible controls.

Back-face typography: was four sizes including two raw values (1.05rem, 1.15rem) that existed nowhere
in the type scale. Now three sizes, all tokens. The Outcome block was styled as a metric display but
the content is sentences, so the 18.4px-to-12px jump landed mid-sentence. Value and description are
now one size, stacked one per line, distinguished by weight only, both at full foreground contrast
per Marco's call.

/playground updated in the same branch as the brief requires: href row, new channel types, a variants
demo using assistive channels and href, corrected usage notes, and href in the code sample.

STILL OPEN: the lightbox has no focus trap. Opening it leaves focus on the card behind, so a keyboard
user cannot reach the close button and is stranded. Next branch.

2026-09-08 | uniform-stat-type | Outcome stats now render as one plain sentence: same size, same
weight, same colour. Dropped the medium-weight lede. The content is sentences, not metrics, so
emphasising half of each one was styling the content never asked for, and the "Outcome" label already
does the hierarchy work. Also fixed a real bug Marco spotted: a ::after non-breaking space was
stacking on top of the template's own inter-element whitespace, rendering a visible DOUBLE space.
Removed the ::after, since the newline between the two divs already collapses to one space when they
are inline and it survives the production build (verified in dist). Three CSS rules collapsed to one.

2026-09-08 | clarify-selected-work-copy | Rewrote the Selected Work opening for accuracy. Two things
were wrong. "I design interfaces people need to use hands-free" made one case sound like the whole
claim; hands-free is now one item in a list of ways someone might interact. And "The channel is
usually new technology" was simply false: voice, camera, gesture and gaze are the ways people
interact with a device, not new technology, so the bridge now states what people need instead. The
paragraph also names the discipline (interaction design), explains what system-level work actually
means rather than assuming the reader knows, and credits the pattern work as serving developers'
apps, not only Google's. Closing line now says reliability is what frees the work up to be a
delightful product experience, Marco's framing, which ties to "delightfully ordinary".

WORD COUNT: section went 174 -> 257 before the first card, +83, which is roughly what the earlier
skimmability pass had cut. Marco approved the trade knowingly: a wrong short paragraph is worse than
a right longer one. If it needs trimming later, the line to cut is "That is how millions of people
came to use their phone through voice, camera, and physical controls", at the cost of "millions".

NOT INCLUDED: Marco mentioned the pattern work reaching apps "including iOS". Left out pending an
exact, defensible phrasing. Do not add it from memory.

2026-09-08 | selected-work-density | Reduced perceived density without cutting words. Split the
opening paragraph in two at "the system in a car", which is also the logical break between identity
and evidence. Introduced a shared .statement type treatment and applied it to BOTH the About sign-off
(.about-closer) and the Selected Work thesis line (.work-statement), which previously had two
different half-measures: one italic-without-size, one size-without-italic. Neither read as
deliberate. .statement is Fraunces italic at --text-xl on a 48ch measure. Serif against the sans body
is a categorical difference, not a difference of degree, so it cannot be misread as an accidental
size bump the way 18px-against-16px was. Fraunces italic is already loaded via BaseLayout's Google
Fonts request. Both classes now carry spacing only; change .statement and both move together.

2026-09-08 | homepage-polish | Three changes after a /design canvas comparing two-column arrangements
(Minimal split, Sidebar, Spread): https://claude.ai/code/artifact/39f1a517-360b-4bed-9fdb-e7d4e1233d5a

1. Bullets pair into two columns above 700px. column-count, NOT grid: grid items can lose their list
   markers. break-inside: avoid stops one splitting across the gutter. Mobile stays single column.
2. One scroll reveal, on the .statement line only. Reuses the pattern from Quote.astro, where a
   statement is likewise marked as a moment. Deliberately the ONLY animated element on the homepage:
   revealing body copy gates reading behind scrolling, which is the opposite of what a skimming
   hiring manager needs. IMPROVEMENT on Quote.astro worth porting back: the hidden state is wrapped
   in @media (scripting: enabled), so with JS off the text simply shows instead of sitting at
   opacity 0 forever, which is what Quote.astro does today.
3. Cut "Click any project below to see the full case study" from the More Projects paragraph. It was
   redundant, since Carousel.astro already renders a CTA pill on every slide, AND inaccurate: four of
   seven slides link to /work/archive, not a case study, and their own CTAs correctly say "View
   portfolio archive".

ALSO in this session: dropped "I am an interaction designer" from the opening (the next sentence is a
stronger opener) and widened the product list to "a phone or another consumer device, the system in a
car, or a service". Removed "an assistive tool" from that list because the same sentence already says
"people with any set of abilities can depend on it", and the brief says accessibility is the evidence
rather than the claim.

2026-09-08 | lightbox-focus-trap | Fixed the lightbox for keyboard users. It had TWO bugs, and the
unreported one was arguably worse.

REPORTED: opening the lightbox left focus on the card behind the overlay. Tab walked through content
the user could not see and never reached the close button, so the only way out was guessing Escape.
Now: WorkCard passes the triggering button in the event detail, focus moves to the close X on open,
Tab is trapped inside the dialog, and focus returns to the exact magnifier pressed on close. The
close guard matters: the Escape listener is always attached, so without it a stray Escape would run
the focus restore while nothing was open.

UNREPORTED: the overlay hid with opacity: 0 and pointer-events: none only. An element at opacity 0 is
still focusable and still in the accessibility tree, so the close button was reachable by Tab while
the lightbox was SHUT, and aria-modal="true" sat on the page permanently. Now visibility: hidden,
with a 0.35s delay so the fade still finishes.

Two things made the fix look like it was not working: the close button had NO focus style at all, so
focus landed with nothing to see; and :focus-visible correctly shows nothing when a dialog is opened
by mouse, so it must be tested with Tab then Enter. Also added a forced style flush before .focus(),
because a visibility: hidden element cannot take focus and a class change is not guaranteed to be
applied before the next line runs.

Unlike WorkCard, the focus ring could live in the component's scoped styles: the dark override here
is [data-theme="dark"] .wlb-close-btn at (0,2,0), which a scoped (0,3,0) rule beats.

Also: aria-label="Project detail" became aria-labelledby="wlb-title", so it announces the project.

2026-09-17 | magnifier-polish | Pixel Magnifier case study polish. Filled the six Contributions rows, cut the Stigma insight and the Future Vision reflection so the page ends on Outcomes, and removed every em dash from the body copy. Statement quotes no longer reserve 400 to 600px of empty height (Quote.astro), three insight cards fit in one row (InsightGrid.astro), two artifacts were cropped to content, and five light-mode AA contrast failures were fixed by moving small slate text to charcoal in SolutionBlock, DesignIntent, the outcomes attribution, and the dark band attribution. Added the missing keyboard focus ring to the contributions accordion. Page height dropped from 16,600px to 14,843px on desktop. NOTE: the 45% battery figure stays by Marco's decision; the 10 MB of PNG on the page and the baked-in frame on solution-distant-signs.png are still open.

2026-12-23 | erg-games-field-note | New Field Note, "Rebuilding my rower’s games: Rowing Games", in Marco's own final text. Listed first under Prototyping on /field-notes and on the homepage, where it carries the automatic "New" badge (posts under 90 days old); the homepage now has 5 cards, an odd last row on desktop, kept by Marco's choice. Two 6 second looping videos recorded from a real November row replayed in the game (a hit, then a miss), embedded with the same inline video pattern as the project pages and added to the /rowing-games landing page in place of its stills, which stay as posters. Added `video + em` to the writing caption rule so video captions match image captions; in a .md file the caption must be a raw <em> directly after </video>. The note links to /rowing-games/ and the Google sign-up form. Also fixed the landing page's Bluefy link dropping into the number column: a grid list item splits text and links into separate cells unless they share one wrapper.

2026-12-23 | rowing-games-landing-polish | /rowing-games landing page polish. Removed the GitHub link; the footer now links to the Field Note. The title and new tagline, "Games that keep your rows on pace and on target.", sit on a solid sky card so the art no longer makes the name hard to read. The hero now keeps the whole 16:9 art in view, so the stone at the top is never cropped: on wider screens the band is 56.25vw tall (capped at 85vh, trimming from the bottom), with the card in the open sky left of the stone's path. Added a "Pause animations" switch for both videos (WCAG 2.2.2): no autoplay, it starts paused under prefers-reduced-motion, and it remembers the choice. "Put" became "Mount" in step 1. New Concept2 disclaimer in the standard "not affiliated with, endorsed by, or sponsored by" form, naming Concept2, Inc. as the trademark owner. New favicon: the rower from Marco's pixel art without the sky or water, as a crisp SVG, plus a 180px home-screen icon on the sky color.

2026-12-23 | rowing-games-signup-copy | /rowing-games follow-ups. "Get new games by email" became "Sign up for new games". The Concept2 disclaimer is now fine print (13px, italic). On phones and windows under 700px the title and tagline sit above the art on the plain sky, without the card frame, with the pause switch stacked under the tagline; on a phone, a switch on the art covered the stone.
