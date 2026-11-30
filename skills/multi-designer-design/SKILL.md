---
name: multi-designer-design
description: Designs a website, landing page or app screen in three stages. Write a brief with marketing skills, send it to three non-Claude designers at once (Google Stitch, Higgsfield, Replicate), then have a neutral reviewer pick the best parts and combine them into one mockup and a build spec. Use when the user wants a site or page designed by something other than Claude, wants options to compare, or names this process.
arguments: subject
argument-hint: [site or page to design]
---

# Multi-designer design

Subject: `$subject`

You do not design the page. You write the brief, run the designers, judge their work
with a neutral reviewer, and turn the result into a spec that builders follow. The user
picks at every gate.

The process has three stages and one handoff:

| # | Stage | Output | Gate |
|---|---|---|---|
| 1 | Brief | Site brief and a design ticket that blocks the build ticket | — |
| 2 | Diverge | One design from each of three designers | User approves spend and accepts terms |
| 3 | Converge | Neutral review, then one combined mockup | User picks parts, then approves the mockup |
| 4 | Build spec | The build ticket, rewritten as the spec | User starts the build |

## Rules that apply to every stage

- **The designers are not Claude.** Claude writes the brief and judges. Claude does not
  draw the page. Do not let a coding agent design the page during the build either.
- **Quote before you spend.** Give the credit or dollar cost of each paid run and wait
  for "go". Prefer free options. A "go" covers that quote, not later rounds.
- **The user accepts terms.** You cannot click "Accept" or "Continue" on terms of service
  for the user. Open the page, untick marketing-email boxes, and ask the user to click.
- **Never invent numbers.** Prices, customer counts, results and testimonials are
  placeholders such as `$[PRICE]` or `[N] customers` until the user supplies real ones.
- **No third-party logos.** Name partner products in plain text. Image models draw real
  brand logos even when told not to. Remove them in the build.
- **Keep the approved logo.** Designers redraw logos. Compare each redraw to the approved
  logo, but keep the approved one unless the user picks a change.
- **Marketing copy never names Claude or ChatGPT.** Say "your agent" or "your AI". This
  applies to the brief, the prompts, and every mockup.
- **Approval goes where the user reviews.** If the project uses Aidelix, use an Aidelix
  ticket and design review, and link `https://app.aidelix.com/reviews/<id>`. Otherwise use
  a GitHub issue and pull request, or a published page with the images.

## 1. Brief

Read what exists first: the product's positioning, the brand kit (logo files, colours,
fonts), the existing site, and any launch ticket.

If marketing skills are installed, use them. Positioning, copywriting, page structure and
pricing-page skills each fit one part of the brief. Do not invent positioning that the
user has not seen. Mark a new claim as a proposal.

Write the brief with [brief-template.md](brief-template.md). It must hold:

1. Positioning: who it is for, the problem, the promise, the proof.
2. Every page, and every section in order, with draft copy.
3. Brand tokens: colours as hex, fonts, logo files, the mascot or motif if any.
4. Guardrails: the rules above, plus any product-specific "do not claim" list.
5. One designer prompt that holds all of the above in plain words.

Publish the brief where the user can read it. Then file a design ticket. Link it so it
**blocks** the build ticket. Nothing gets built before the user approves a design.

## 2. Diverge

Send the **same** designer prompt to three designers at the same time. The same prompt
makes the designs comparable.

| Designer | Model | Cost | Output | How |
|---|---|---|---|---|
| Google Stitch | Gemini | Free | Editable HTML, Figma export | Browser, in the user's Google account |
| Higgsfield | GPT Image, highest quality setting, 2K | Credits | Static images | Higgsfield MCP: estimate cost, then generate |
| Replicate | Nano Banana Pro, 4K | Pay per run | Static images | Replicate MCP: create a prediction |

For each designer, ask for the same screens. The default is home, pricing and 404, each
on desktop and phone. That is six screens per designer.

Before you spend:

1. Check each balance.
2. Get a cost estimate from the tool. Where a tool gives no quote, say that the number is
   your estimate.
3. Send one message with the total cost and any terms the user must accept.
4. Start the free designer while you wait.

If a designer is not available, say so and continue with the others. If the user names
another designer, give it the same prompt.

Upload every screen to the design review, grouped by designer. Give one line per designer
on its strength and its rule breaks.

### Known traps

- Image models put invented prices and stats in the page. List each one so the build
  replaces it.
- Image models misspell words in long copy. Read every heading and button.
- A cloud sandbox can be blocked from the image host's download URL. Download the file
  from a place that can reach it (for example, the image tool's own sandbox), then upload
  it to the review.
- Image links can expire. Put the files in the review or the repository, not only links.

## 3. Converge

### Neutral review

Start a reviewer subagent with clean context. Give it the brief, the guardrails, and all
screens, labelled A, B and C. Do **not** tell it which design you or the user prefer.
Use [reviewer-prompt.md](reviewer-prompt.md).

The reviewer returns:

- A critique of each design against the brief and the guardrails.
- Every rule break: invented numbers, third-party logos, wrong product, wrong section
  order, off-brand colours.
- A verdict on each logo redraw against the approved logo, at full size and favicon size.
- The best parts of each design, and a recommended mix.

Give the user the review in short form: best overall, best part of each, the rule
breaks, and the recommended mix. Add your own recommendation and label it as yours.

### Combined mockup

The user picks the parts. Build one mockup from those picks and the recommended mix.

1. Use the highest-quality image model. Give it the chosen designs as reference images.
2. Name each part and the design it comes from, for example "the mascot from C, holding
   the glowing object from B".
3. Keep the guardrails: placeholders for numbers, approved logo only, no third-party
   logos.
4. Check the result against the guardrails. List what is still wrong. Fix it with
   another run, or carry it into the build spec as a fix.

Publish the combined mockup as a link the user can open: a new revision of the design
review, or a published page with every image. A file path in a sandbox is not a link.
Ask the user to approve it there.

## 4. Build spec

After the user approves, rewrite the build ticket as the spec. Use
[build-spec-template.md](build-spec-template.md). It holds:

- Links to every approved mockup, and the files themselves.
- The section order for each page, with the final copy.
- Every fix the review found: typos, colour corrections, logo fixes.
- Placeholders for every price and stat, listed by location.
- Plain text for every partner product. No third-party logos.
- The brand tokens and the design system the project uses.
- A mascot or illustration cutout on a transparent background, so builders use the
  approved art and do not redraw it. Check the cutout by eye. Background-removal tools can
  delete a held object (for example, a glowing ball). If that happens, make your own
  cutout from the approved image.
- A page with no mockup (for example, pricing) is built in the same style with
  placeholders. The user reviews its copy before launch.

Close or move the design ticket so it no longer blocks the build. Tell the user how to
start the build. Do not move a ticket to Ready if the project keeps that step for a
human.

## When the run ends

Report, in this order:

1. The link to the approved mockup and the build ticket.
2. The total spend, by designer.
3. What the user must do next, for example "move the build ticket to Ready".
