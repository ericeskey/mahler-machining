# Prompt for Claude Design

Paste this into Claude Design after duplicating the scoreboard.darkhorse.works site as the base. Provide the files listed at the bottom.

---

Use the duplicated scoreboard.darkhorse.works site as the base. Keep its design system, structure, and interaction model exactly. Replace only the content, following the copy file provided.

## Keep exactly as-is

- The full house design system. Dark theme, IBM Plex typography, the teal, ember, gold, and violet accents, spacing, and all existing styling.
- The spine structure with progressive section reveals (the "lock" pattern), the eyebrow labels, and the top progress nav.
- The card interaction model in the Listen section. Each card can be affirmed, corrected, or skipped, tracks progress, and opens into a fuller detail panel. Keep the "add what we missed" card at the end.
- The flag interaction on the essays (the "too close to home" flagging that marks passages).
- The record mechanism at the close. Everything the reader affirms, corrects, adds, or flags collects into a record saved in the browser, downloadable as a single plain-text file.
- Full mobile responsiveness.
- The single self-contained page. No backend, no external calls, state stays in the browser.

## Change these

1. **Audience and framing.** The site is for Adam and Trudy Mahler. Use the landing copy from the file. Remove any reference to the prior recipient, project, or subject matter.

2. **Listen section.** Replace the eight readback cards with the eight Mahler cards from the file. Each card has a short readback (the visible headline claim) and an "opens into" panel (the fuller detail, shown on expand). Preserve both layers. The expand panel is where the depth lives, so do not truncate it.

3. **Bridge section.** Replace with the single "question under the question" block from the file.

4. **Essays.** The reference has two essays. This site has four. Add two more essay sections in the same pattern, same flagging behavior, same contents-list-per-essay. Essay bodies come from the four article files, in this order: (1) The Baton Never Touches the Ground, (2) A Signed Letter of Intent Is Not a Hand, (3) You Do Not Need a Better Broker. You Need a Panel, (4) A High Sale Price Can Be a Bad Retirement. Use the short framer from the copy file to introduce each one on the bridge and in its header.

5. **Close.** Replace with the standing-offer and record copy from the file.

6. **Remove the case room and the research-file link for this version.** The spine is Landing, Listen, Bridge, four Essays, Close. Nothing off the spine. If a "says who" evidence layer is added later, it will be a separate decision.

## Voice rules (apply to any copy you generate or adjust)

The client dislikes machine-written tells. Hold to these on every line.

- No em dashes anywhere. Use periods or commas, or rewrite the sentence.
- Colons only as labels. Not inside flowing sentences.
- No opening filler. Do not start sentences with "It is worth noting," "Importantly," "In essence," "At its core," "Ultimately," "Here is the thing," or similar. Start with the point.
- No slop words. Avoid "delve," "navigate," "landscape," "tapestry," "testament," "underscore," "crucial," "vital," "robust," "seamless," and empty three-part lists.
- Plain, concrete, direct. Short sentences are fine. One idea per sentence.
- Every line serves the Mahlers' interests, not ours. This is their tool to use and forward, not a pitch.

## Names and facts to keep straight

- Adam and Trudy Mahler are the owners and landlords.
- Mahler Machining is the business they built and sold. It now operates under new ownership and is their tenant. The business still carries their name.
- The building is roughly 20,000 square feet across two legal parcels, the smaller of them about 5,000 square feet, in Coquitlam, BC.
- Do not put the rent figure or any surrender dollar amounts on the site.

## Files provided

- `mahler-microsite-copy.md` (all site copy, mapped section by section)
- `the-baton-never-touches-the-ground.md` (Essay 1)
- `a-signed-letter-of-intent-is-not-a-hand.md` (Essay 2)
- `you-dont-need-a-better-broker.md` (Essay 3)
- `a-high-sale-price-can-be-a-bad-retirement.md` (Essay 4)
