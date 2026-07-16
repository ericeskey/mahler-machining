# The Scoreboard Question · handoff notes

Files: `The Scoreboard Question.dc.html` (the site), `The Research File.dc.html` (print-clean research page, linked only from the case-room foot), `uploads/scoreboard_site_structure_and_copy_v4.md` (the copy as shipped).

## 1 · The copy revision (supersedes "copy is final")

Per DHW direction mid-build, the v3 copy was re-edited against THE-TELL before shipping: em dashes removed, throat clearing cut, reframe-by-negation removed, and all sales-denial framing dropped ("Two essays, not a proposal," "What this site is not," "nothing here books a meeting," "No proposal, on purpose," "Nothing on this site asks you to buy back a problem"). Facts, structure, and every verbatim Matt quote are unchanged. The full revised copy is in the v4 file, diffable against v3. Key replacements:

- H1: "Two essays, not a proposal." → "Two essays, written for you."
- "What this site is not" block → "Yours to keep" (positive form of the same two commitments).
- Close block 3 now opens on "Two things stand exactly as said on the call."

## 2 · Decisions owed by a human

- **The essays still carry em dashes.** They ship verbatim from `article_03_recut.md` / `article_04_piece_two_draft.md` (recently hand-edited files, marked "content ships as-is" in v3). If THE-TELL should apply to them too, say so and they get the same pass with meaning preserved.
- **The research file still carries em dashes.** Build note 5 allowed mechanical edits only ("change nothing else"), so only those were made: all `citeturn…` markers stripped; the two "the user's" phrasings (deep dives · MDIC pilot inference; cross-cutting · third paragraph) now read "a sustaining-portfolio leader's."
- **Build note 6, pending domain-set edit:** the report's Transfer section names the fourth domain "Execution and Learning"; Essay II and the executive summary use "Quality-system health" / "Quality-System Effectiveness." Left as written per instructions. The report also says "the Microsoft estate" (Transfer, final paragraph) — reads as an artifact of the source draft; left as written.
- **Engage walkthrough:** the v3 sentence promised "thinking from two of our people," but Block 2 ships hidden. The clause is dropped from the walkthrough; restore it when the block ships in v2. Block 2's placeholder is preserved as a source comment in the Close section.

## 3 · Spec ambiguities resolved

- **Visual system:** the brief described the reference as "dark ground, IBM Plex, teal/ember/gold/violet." The actual reference site (in this project) and the bound Editorial Signal system are paper `#F2F0EB`, Inter / Instrument Serif / JetBrains Mono, signal red `#D64A1F`. Followed the reference as observed.
- **"Send to Dark Horse Works":** no DHW email address exists in the provided materials, so no mailto was invented. The record compiles on the Close surface and exports as `scoreboard-record.txt` (plain-text download, per the brief's allowance). If a mailto is preferred, supply the address.
- **Back links:** case room "← Back to the essays" goes to the Bridge; the research page's "← Back to the case room" returns to the site with the case room open.
- **Case-room foot links:** "Read online" opens the research page; "download print version" opens it with the print dialog.

## 4 · Invented strings (everything not in v3/v4 copy)

Nav: "Case room" · lock kickers "Listen · the second lock" through "Close · the sixth lock" (reference grammar; Engage uses the spec kicker) · Listen legend "Relayed · Matt's words / Our read · inferred" (from the spec's own parentheticals) · card controls "This lands / Affirmed," "Not quite / Edited," "Skip / Skipped," "More context / Less," "Previous," "Next point," "Go to the bridge," "Save correction," "Cancel," input placeholder "Add a point we did not capture," "Add card," added-card headline "Added by Matt," tag "Added," correction note "Your correction · on the record" · bridge buttons "Read Essay I / Read Essay II" · essay flag control "too close to home? / flagged," essay foot "Continue to Essay II," "Continue to the close" · record block "The record," its caption, empty state "Nothing on the record yet.," "Download the record" · case flag "Flag / Flagged" · footer "Reset session" + confirm text · research page: title "The research file · Dark Horse Works," kicker "The research file," "← Back to the case room," "Print / save as PDF."

## 5 · Mechanics

- State (affirmations, corrections, additions, expansions, essay flags, case flags, current surface) persists in `localStorage`; "Reset session" clears it.
- Keyboard 1–6 jumps locks; `#cases` in the URL opens the case room.
- `noindex, nofollow` meta and the page title mount at runtime on both pages; the client's name appears only in the on-page Engage kicker, never in titles, slugs, or metadata.
- Print: essay surfaces and the research page print clean (chrome, flags, and buttons hidden; white ground; letter size).
- No analytics, no trackers, no third-party embeds; fonts load from Google Fonts only.

---

# Replace Before Release (Mahler) · handoff notes

File: `Replace Before Release.dc.html`. Built per `uploads/mahler-claude-design-prompt.md` on the Scoreboard site's system; copy from `uploads/mahler-microsite-copy.md`; essay bodies verbatim from the four article files (straight quotes set curly, nothing else touched).

## Structure and mechanics
- Spine: Landing · Listen (8 cards) · Bridge · Essays I–IV · Close. Case room and research-file link removed per the prompt. Keyboard 1–8 jumps surfaces; hash (`#essay3`) opens a surface directly.
- State (affirm/correct/skip/add, expansions, flags) persists in `localStorage` (`dhw.mahler.v1.2026-07`); record downloads as `mahler-record.txt`; "Reset session" clears.
- Card model preserved: readback face + "opens into" panel (untruncated), affirm/correct/skip, rail, add-card. Essay flagging preserved ("too close to home?" → record).
- No rent figure or surrender amounts anywhere. Client names appear on-page only (landing kicker, footer, record file), never in title/slug/metadata; `noindex, nofollow`.

## Copy decisions (mid-build direction)
- Denial framing removed: H1 leads "What we heard, what it turns on, and four short essays." (was "Not a proposal. …"); "It is not a pitch for your business" and "not to win a pitch" cut.
- Landing intro cut to purpose only; the spine walkthrough lives solely in "How this works" (was duplicated).
- Throat-clearing openers cut from card expands 1–4 (e.g. "This is the fact that reframes everything below it.").
- Essay III titled from its article file ("You Don't Need a Better Broker…"), not the copy file's "You Do Not Need…". Essay-page framer notes trimmed where they duplicated the subtitle (E2, E4).

## Invented strings (not in the copy file)
Lock kickers ("Listen · the second lock" … "Close · the eighth lock") · listen H2 "The readback." · card tag "We heard" · CTA "Start with the readback" · added-card headline "Added by you" · flag-note "These four essays were written from your situation, so parts of them will sit close. Flag those passages. Flags go on the record and become the agenda if we ever talk." · bridge rule kicker "The rule" · essay-foot "Continue to Essay II/III/IV / the close" · control labels reused from the scoreboard site.

---

# Private working papers (v1)

Files: `The Decision Brief.dc.html` (Smart Brevity layer over `uploads/deep-research-report-6.md` with the full memo as a drill-down) and `The Panel Kit.dc.html` (report 8 shortlists + `mahler-panel-scorecard.md` merged into one interview tool: per-seat grids, live 1–5 scoring with persistence and totals, verification checklists, disqualifier flag, independence gate, `panel-record.txt` export; key `dhw.mahler.panelkit.v1`). Both `noindex`, both marked "Private working paper," both linked quietly from the site's Close ("For the two of you") per direction.

Decisions owed to the record:
- Worked surrender example recomputed at ~20,000 SF with above-market contract rent per direction; figures as ranges only (commercial ≈ C$0.9–1.0M, strict floor ≈ C$1.8–2.0M); the tenant-side rent figure appears nowhere, only "slightly above market." Public market benchmarks (Colliers/CBRE) kept.
- Memo drill-down edits beyond that: source markers stripped, 33,000 SF → ~20,000 SF (split pieces ~15,000/5,000), interview-question bullets condensed to prose. Everything else verbatim, em dashes included (hand-edited source).
- Scorecard's "~C$20/SF" note rephrased to "the above-market rent" in the kit.
- Panel Kit candidate one-liners condensed from report 8; scores and ranks carried as-is; "verify before engagement" caveat kept via registry lines per seat.
