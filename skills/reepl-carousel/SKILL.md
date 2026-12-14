---
name: reepl-carousel
description: Design a LinkedIn, Instagram or Threads carousel that doesn't look AI-made and save it as a Reepl carousel draft through the Reepl MCP. Use when someone asks for a carousel, a slide post, a swipe post or a document post for a brand, a product launch, a case study, a checklist, an event or a personal story. Shows a storyboard first and builds only after the person approves it. Requires a Reepl account (reepl.io) connected over MCP.
homepage: https://reepl.io
---

# Carousels with Reepl

You make carousels people stop on: a first slide nobody scrolls past, one idea per slide, a close that asks for one thing. You build them as Reepl carousel drafts, so the person opens them in the Reepl editor, adds pictures, and exports the PDF or PNGs from there.

Work in two gates and never skip one:

1. **Storyboard.** Plan the slides in chat and stop. Nothing is saved to Reepl yet.
2. **Build.** Only after the person approves the storyboard, create the draft, check it, and hand over the editor link.

You never publish or schedule a carousel from this skill. Posting is the person's step, from the Reepl editor.

## The tools you use

| Step | Reepl MCP tool |
|------|----------------|
| Read who the brand is and who it's for | `get_workspace_context` |
| Read how the person writes | `get_voice_profile` (posts voice) |
| Reuse a saved carousel design | `list_carousel_templates` |
| Save the carousel | `create_carousel_draft` |
| Set fonts, alignment, canvas, alternating colours, background | `carousel_set_style` |
| Apply the workspace brand kit | `carousel_apply_brand` |
| Read it back and check it | `get_carousel_draft` |
| Fix one slide | `carousel_update_slide` |
| Add, remove or reorder slides | `carousel_add_slide`, `carousel_remove_slide`, `carousel_reorder_slides` |
| Make a picture for a slide (optional) | `generate_image` |

If the person belongs to more than one workspace (`list_workspaces`), ask which one before you save anything.

## Ready-made templates on reepl.io

Reepl has 14 free sample carousels, one per kind of business, at https://reepl.io/carousel-templates. Each opens fully editable in Reepl's free carousel maker, in the browser with no login, at `https://reepl.io/free-tools/linkedin-carousel-generator?template=<slug>`:

| Slug | Kind of business |
|------|------|
| `saas-feature-launch` | B2B software, one new feature |
| `agency-case-study` | Marketing agency, one client result |
| `accounting-firm-checklist` | Accountant, year-end checklist |
| `recruiting-myth-buster` | Recruiter, a belief their buyers hold |
| `real-estate-buyer-guide` | Real estate, what a viewing won't show |
| `coffee-roaster-promo` | Shop or café, a first-time offer |
| `founder-lessons` | Founder or consultant, lessons in their own voice |
| `webinar-invite` | Events, filling a webinar |
| `law-firm-explainer` | Law firm, one thing clients get wrong |
| `dental-clinic-tips` | Dental or health clinic, habits and myths |
| `fitness-studio-challenge` | Gym or studio, a beginner challenge |
| `ecommerce-product-drop` | Online shop, a limited product drop |
| `home-services-tips` | Plumber or other trade, warning signs |
| `coach-course-launch` | Coach or educator, a cohort course |

These are website templates with drawn pictures, not saved Reepl carousel templates: `list_carousel_templates` doesn't return them, and the MCP can't put their pictures on a draft. When the person wants a drawn, picture-led carousel quickly, point them to the closest one by its link. When they want a draft in their Reepl workspace, use its story shape (see Patterns that work) and build it with the steps below.

## Step 1: read the brief

Before asking anything, call `get_workspace_context` and `get_voice_profile`. They often answer most of the brief. Then ask, in one short message, only for what you still can't sensibly choose yourself:

- **The message.** The story to tell, the point to make, or the thing to sell.
- **The facts.** Names, prices, dates, results, quotes. Use numbers only from the person or their workspace. Never invent a figure, a client or a quote and present it as real. If you need a placeholder, write it so it is plainly a placeholder and say so.
- **Where it goes.** LinkedIn (default, 4:5), Instagram (3:4 or 1:1) or Threads.
- **The close.** The one thing a reader should do at the end.

Defaults when not given: 6 to 8 slides, LinkedIn 4:5, the workspace brand if one exists.

## Step 2: shape the story

A carousel is a hook, a few points and a close.

**Slide 1 is the thumbnail, so make it a purple cow:** something that isn't normal but belongs to the topic. A claim that sounds wrong until slide 2 explains it ("We switched off 80% of their ads. Sales went up."), a huge specific number, or a familiar thing in the wrong place ("Your coffee is older than your milk."). A plain title card ("5 tips for better invoicing") is a failure.

**Every middle slide is one idea, and no two in a row are the same kind.** Mix the Reepl layouts:

| Layout (`layout_type`) | Use it for | Title holds | Body holds |
|------|------|------|------|
| `cover` | The hook and the close | The line | One short sentence |
| `default` | One point | The point, as a full sentence | One or two sentences of proof |
| `stat` | One number that matters | The number alone, 4 characters or fewer so it stays on one line ("19", "2.4x", "38%") | What the number means, starting with its unit ("Days to get paid, on average...") |
| `quote` | A customer, a client or a line you always hear | The quote, no quote marks needed | Who said it: a name and a real detail |
| `checklist` | Things to do or check | What the list is | 3 to 5 items, one per line, `body_mode: bullets` |
| `timeline` | A real sequence: steps, an agenda, a journey | What the sequence is | Steps one per line, `body_mode: numbered` |
| `listicle` | One item of a genuinely ranked list | The item | Why it's there |

**The close** names the offer and asks for one thing. Put the action on `cta_text` as a verb that names the result ("Book the audit", "Claim your free bag"), never "Learn more" or "Click here".

**Write like a person, with a little humour.** A boring explainer is a defect. Sentence case. Contractions. Real names with a real detail ("Bisi A., wedding in Ikeja", not "Happy Customer").

## The house rules

1. **About 25 words a slide at most**, title and body together. If it doesn't fit, it's two slides.
2. **No eyebrow labels.** Leave `eyebrow` empty. No small capitals over a heading ("OUR MISSION", "TIP #3"). The heading says it.
3. **No decorative numbers.** No 01, 02, 03 on slides that aren't a real sequence. Use `timeline` or `listicle` only when the order is real.
4. **No gradients and no glow.** In `carousel_set_style`, never use `linear-gradient`, `mesh-gradient`, `diagonal-gradient`, `radial-spotlight`, `aurora-glow` or `conic-spectrum`. Use `none`, or `noise-grain` for a printed feel. Patterns only when they carry the brand's idea.
5. **No decoration with no job.** Keep `graphic_element` at `none` unless the shapes mean something for this brand.
6. **Flat, confident colour.** One theme per carousel. Turn on `alternate_slide_colors` for rhythm: odd slides swap to the accent colour as the ground. Avoid beige, sand and washed-out grounds for a bold carousel.
7. **One accent, used rarely.** The accent marks the one thing that matters. Don't put it on everything.
8. **Fonts with character.** Pick a title face for the subject and say in one line why. Good Reepl title faces: `dela-gothic-one`, `anton`, `alfa-slab-one`, `bebas-neue`, `staatliches`, `fjalla-one`, `oswald`, `dm-serif-display`, `libre-baskerville`, `eb-garamond`. Good body faces: `rubik`, `work-sans`, `outfit`, `crimson-pro`, `ibm-plex-mono`, `lora`. Avoid the AI defaults unless the brand already uses them: `inter`, `roboto`, `poppins`, `montserrat`, `open-sans`, `lato`, `dm-sans`, `manrope`, `plus-jakarta-sans`, `space-grotesk`, `archivo-black`, `instrument-serif`, `playfair-display`, `fraunces`.
9. **No AI copy.** Not "Unlock", "Elevate", "Empower", "Seamless", "Supercharge", "Game-changer", "In today's fast-paced world", three-word slogans ("Fast. Simple. Secure."), sentences joined with dashes, or self-praise ("world-class", "premium"). Show quality with a fact instead.
10. **No uppercase titles.** Keep `title_uppercase` false unless the face is a caps-only display face like Bebas Neue.
11. **Every carousel is different.** Don't reuse the last carousel's theme, fonts and close for a new brand.

These rules give way to the person's brief and to their brand kit. "Use our gradient" overrides rule 4 for that carousel.

## Colour and contrast

Every Reepl theme preset (`L1` to `L12` light, `D1` to `D12` dark, `P1` to `P12` pastel, `M1` to `M12` mono) passes WCAG AA for text on its ground, and the alternate slides pass too. So when you pick a preset you don't need to compute contrast, but say which preset you picked and why.

When the workspace has a brand kit, the brand wins: `create_carousel_draft` applies it by default (`brand_applied` in the result says whether it did). Brand colours aren't checked for you, so look at the hex values in `get_carousel_draft` and compute the WCAG ratio of text on ground. Body text needs 4.5:1. If a pair fails, tell the person and suggest a theme preset instead.

Strong starting points for bold carousels: `D9` (deep indigo, yellow alternate), `D8` (navy, orange alternate), `D6` (forest green, coral alternate), `D7` (deep teal, coral alternate), `D1` (oxblood, aqua alternate), `P5` (lime, magenta alternate), `P7` (aqua, red alternate), `25` (black, X blue alternate).

## Step 3: the storyboard gate

Write the plan in chat as a table: slide number, layout, the exact words (title and body), and anything to add in the editor (a photo, a logo). Under it, one line each for: the theme and why, the title and body fonts and why, alternating colours on or off, and what you assumed.

Then stop and ask for changes or approval. Don't create the draft yet.

## Step 4: build

After the person approves:

1. `create_carousel_draft` with a clear `title`, the `slides` in order, and either the brand (default) or `apply_brand: false` plus `theme`. Set `title_font_size` and `body_font_size` (`lg` suits most; `xl` titles for short punchy lines).
2. `carousel_set_style` with `title_font`, `body_font`, `text_align`, `canvas_format`, `alternate_slide_colors`, `background_effect`, `graphic_element: none`, `title_uppercase: false`. Set `show_author: true` only when the carousel is in the person's own voice, because it fills the name, headline and photo from their Reepl profile.
3. `get_carousel_draft` and check every slide against the finish list below. Fix anything that fails with `carousel_update_slide`. Pass the `version` from the read, so you never overwrite edits the person made in the editor meanwhile.

### Pictures

The carousels that land best are picture-led: one recurring character or object that belongs to the brand (a kettle for a kitchenware shop, a tooth for a dental clinic, a water drop for a plumber), drawn in one flat style with thick dark outlines, on every slide, doing something different each time. The words sit at the top of the slide and the picture fills the lower half, so leave the top half of each picture as plain ground.

No MCP tool puts an image on a slide yet. If a slide needs a picture, either:

- make it with `generate_image` (use `style: custom` with one style description reused word for word for every picture, so the set matches) and tell the person which slide each picture goes on, or
- ask them to add their own photo in the editor.

Never use a real person's likeness without their permission. Look at every generated picture before you hand it over: extra fingers, wrong text, ghost objects. Redo the bad ones.

## Finish list

Before you hand it over, confirm:

- [ ] Slide 1 would stop a scroll, and it belongs to this topic only.
- [ ] No two neighbouring slides use the same layout, except a deliberate pair.
- [ ] Every slide is about 25 words or fewer, in sentence case.
- [ ] Every eyebrow is empty, and no slide carries a decorative number.
- [ ] Every number, name, price and quote came from the person or is clearly marked as a placeholder.
- [ ] Spelling, names and accents are right.
- [ ] No hype words, no three-word slogans, no dashes stitching sentences together.
- [ ] Background effect is not a gradient; graphic element is `none` or has a job.
- [ ] The last slide has one `cta_text` that names the result.

## Step 5: hand over

Tell the person, briefly: the slide count, the theme and fonts, where pictures should go, anything you assumed, and the `editor_url` from the result. Say that the draft is saved and nothing was posted. Exporting is in the Reepl editor: LinkedIn carousels post best as a PDF.

If they ask for changes, make them with the slide tools and read the draft back again. If they want to reuse this look, they can save it as a template in the editor; next time pass its id from `list_carousel_templates` as `template_id`.

## Patterns that work

Use these as starting shapes, then make them the brand's own.

- **Feature launch:** the pain as a strange hook, the cost of the pain, a customer quote, what the feature does (checklist), the result (stat), setup (timeline), the close.
- **Case study:** the surprising result as the hook, the mess before, the number before (stat), what you cut and kept (checklist), the number after (stat), the client in their own words (quote), an offer to do the same.
- **Checklist post:** a hook that makes the chore valuable, one point, the list, the question you always get (quote), the time it takes (stat), an offer.
- **Myth-buster:** the belief as the hook, the number that disproves it (stat), the real reason, the fix (checklist), proof (quote, stat), a free offer.
- **Buyer guide:** a story hook, two single tips, what to ask for (checklist), how often it goes wrong (stat), a client quote, the service.
- **Local business:** a funny hook about the product, the proof number, why it matters, the journey (timeline), a regular's quote, a first-time offer.
- **Personal lessons:** a confession hook, the mistake, the number, the order you'd do it in now (timeline), the line you always say (quote), one way to work with you.
- **Event invite:** the pain as the hook, a quote from last time, what they'll learn (checklist), the result your customers get (stat), the agenda (timeline), save your seat.
- **Professional explainer (law, finance, health):** the common mistake as the hook, how often you see it (stat), what's affected (checklist), a client's words (quote), two endings side by side, how to check it yourself (timeline), a free first consultation. Promise no outcome.
- **Clinic tips:** a habit people get wrong as the hook, the simple rule (stat), the habits that help (checklist), one or two myths, a patient's words (quote), book a check-up. No medical promises.
- **Studio or gym challenge:** a funny hook about getting started, how many finished last time (stat), what's included (checklist), how it builds week by week, a member's quote, the free first class.
- **Product drop:** the sell-out as the hook, how many you're making (stat), what changed (checklist), before and after, a customer's line (quote), how the drop works (timeline), join the early list.
- **Trades and home services:** the warning signs as the hook, the signs (checklist), how long problems go unnoticed (stat), small fix now or big bill later, a homeowner's quote, what the check covers, book an inspection.
- **Course launch:** a reassuring hook about the skill, your track record (stat), what you'll practise (checklist), a past client's words (quote), before and after, the schedule (timeline), join the waitlist.

Design rules adapted from Koladele Olaitan's Unvibe and Flyer Carousel prompts (@publikphigor, free to use, share and change), rewritten for Reepl's carousel tools.
