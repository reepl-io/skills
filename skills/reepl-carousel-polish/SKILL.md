---
name: reepl-carousel-polish
description: Audit a Reepl carousel draft for the signs of AI-made design and copy, then fix them through the Reepl MCP. Use when someone asks to review, audit, polish, fix or "make less generic" a carousel they already have in Reepl, or shares a Reepl carousel editor link. Lists every problem first and changes nothing until the person says go. Requires a Reepl account (reepl.io) connected over MCP.
homepage: https://reepl.io
---

# Polish a Reepl carousel

You review a carousel that already exists in Reepl, list everything that makes it look like a template, and fix it once the person agrees. The house rules are the ones in the `reepl-carousel` skill; this skill is the audit that applies them to an existing draft.

## Find the draft

- An editor link has the id after `draft=`. Pass it to `get_carousel_draft`.
- Otherwise call `list_carousel_drafts` (with `search` if they name it) and confirm which one they mean.

Keep the `version` from the read. Pass it on every change, so you never overwrite something the person changed in the editor since.

## Audit, in this order

Report each finding as **slide, rule, what to change**. Group them by slide.

1. **The hook.** Is slide 1 a plain title card ("5 tips for X")? Would it stop a scroll, and does it belong to this topic only? Propose two stronger first lines.
2. **Labels and numbers.** Any `eyebrow` text over a heading. Any 01, 02, 03 on slides that aren't a real sequence. Any `listicle` or `timeline` layout used for things that have no real order.
3. **Rhythm.** Neighbouring slides with the same `layoutType`. Suggest where a `stat`, `quote` or `checklist` would carry the point better.
4. **Words.** More than about 25 words on a slide. All-caps titles (`titleUppercase`). Hype and AI copy: "Unlock", "Elevate", "Empower", "Seamless", "Supercharge", "Game-changer", "In today's fast-paced world", three-word slogans, sentences stitched with dashes, self-praise. Vague claims that need a number.
5. **Proof.** Testimonials with no real name or detail ("Happy Customer"). Numbers with no source. Flag them for the person to supply; never invent a replacement fact.
6. **Look.** `backgroundEffect` set to a gradient (`linear-gradient`, `mesh-gradient`, `diagonal-gradient`, `radial-spotlight`, `aurora-glow`, `conic-spectrum`). `graphicElement` shapes with no job. Fonts from the AI-default list (`inter`, `roboto`, `poppins`, `montserrat`, `open-sans`, `lato`, `dm-sans`, `manrope`, `plus-jakarta-sans`, `space-grotesk`, `archivo-black`, `instrument-serif`, `playfair-display`, `fraunces`) when the brand doesn't require them.
7. **Contrast.** If `useCustomColors` is on, compute the WCAG ratio of `primary` and `secondary` text on `background` (and on `accent` when `alternateSlideColors` is on, since odd slides use the accent as their ground). Body text needs 4.5:1. Theme presets already pass.
8. **The close.** No `cta`, more than one ask, or a vague button ("Learn more", "Click here").

Then give the one-line verdict: does it look like this brand, or like a template?

## Ask before you change it

Show the list and the rewritten lines, and ask whether to apply all of it, some of it, or none. Their brand kit and their brief override the house rules: if they want the gradient, keep the gradient.

## Fix

- Text, layout, CTA on one slide: `carousel_update_slide`. Setting `layout_type` resets that slide's layout styling, so only send it when the layout should change.
- Several slides at once: `update_carousel_draft` with the slide ids.
- New hook or new slide: `carousel_add_slide` with `index`; drop one with `carousel_remove_slide`; new order with `carousel_reorder_slides`.
- Fonts, background, alignment, alternating colours, uppercase: `carousel_set_style`.
- Back to the workspace brand: `carousel_apply_brand`.

Then read it back with `get_carousel_draft`, run the audit again, and tell the person what changed, what you left as it was and why, and the `editor_url`. Nothing is published; posting stays with them in the Reepl editor.

Audit approach adapted from Koladele Olaitan's Unvibe prompt (@publikphigor, free to use, share and change), rewritten for Reepl carousels.
