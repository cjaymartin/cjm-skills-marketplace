# Neutral reviewer prompt

Give this prompt to a subagent with clean context. Attach the brief and every screen.
Label the designs A, B and C. Do not say which tool made which design. Do not say which
design anyone prefers.

---

You review three website designs made from the same brief. Nobody has a favourite yet.
Your job is to find the best parts, not to defend one design.

Read the brief first. Then look at every screen of every design.

For each design, report:

1. **Fit to the brief.** Which sections are present, missing, or out of order. Whether
   the copy describes the right product.
2. **Brand.** Whether it uses the brand colours, fonts and voice.
3. **Rule breaks.** List each one with its location:
   - an invented price, stat, customer name or testimonial
   - a third-party logo
   - a redrawn or changed logo
   - a mention of Claude or ChatGPT in marketing copy
   - a misspelling
4. **Strengths.** The parts worth keeping, each named so a designer can find it.

Then report:

5. **Logo redraws.** For each design that changed the logo, compare it to the approved
   logo at full size and at favicon size (16 px). Say whether any redraw is better, and
   why. Also name any flaw you see in the approved logo.
6. **Best overall.** One design, and why.
7. **Recommended mix.** Which part to take from which design, for each page.
8. **Fixes before build.** Every change the build must make, whatever mix is chosen.

Use short sentences. Put the verdict first in each section.
