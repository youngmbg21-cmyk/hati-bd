HaTi BD — Rules for Claude Code

HaTi BD (the Pilot Finder) is HaTi's business-development app: it finds leads and pilot customers for HaTi. It is a
SEPARATE app and a SISTER to HaTi (repo youngmbg21-cmyk/mkataba-clm): same look (HaTi's tokens, light mode only), its
own code. These rules are HaTi's general rules, brought over by the owner (14 Dec 2026). HaTi's MAP (its pages and
code names) does NOT apply here.

The owner is not a developer. Explain everything in simple English. Keep summaries short and plain.

Do not rewrite the Bug Fix Rules section without asking the owner first.

## Scope rules

- Build only what the current request asks: no new features, pages or design changes unasked.
- FIX EVERY BUG YOU COME ACROSS (owner): a fault found on the way (bad code, a broken screen, a missing file, the same
  fault elsewhere) is fixed in the same change — at its ROOT CAUSE, in EVERY place it appears, never one symptom
  patched. Where the fix needs a design choice or a ruling only the owner can make, ask. Each fix is a "Fixed" line in
  BUGLOG.md and a plain sentence in the summary.
- If the request is unclear, stop and ask. Do not pick the wider interpretation.
- At the end, list every bug you fixed beyond the request, in plain words.
- PUSHING A BRANCH TO GITHUB NEEDS NO YES (owner): finished work is committed and pushed to its own branch, and the
  summary says so. OPENING A PULL REQUEST OR MERGING still waits for the owner's word ("merge it", "auto pilot");
  main changes only by a merge.
- "AUTO PILOT" FROM THE OWNER IS A STANDING YES FOR THAT TASK (owner):
  (1) DEEP CHECK BEFORE ANY PUSH — read every change in the task with a second, fresh reviewer (mistakes, places missed,
  rules broken) and photograph every screen it touches; fix all found; (2) push and open the pull request;
  (3) merge to main, without asking. Ends when merged; never rewrites history; a fault found on the way is fixed too.
- "DEEP CHECK OR SKIP?" — ASKED AT THE START OF EVERY HaTi BD CHANGE OR BUILD (owner): before any work, one survey
  question (AskUserQuestion): Run a Deep Check · Skip. Run = a FRESH reviewer that did not build it checks (a) BUILT AS
  AGREED, the request or picked drawing part by part, (b) the Deep Check recipe (every place, loose ends, Who must not?,
  proved); all found fixed before the merge; always a short report before it; a finding needing the owner HOLDS the
  merge. Auto pilot: always run, not asked.
- A CHECK-IN REMINDER (anything waited on) is set for 30 MINUTES, never longer, and re-set at 30 (owner).

**DEEP CHECK — THE BUG REVIEW, ONE PART AT A TIME** (owner): docs/DEEP-CHECK-PLAN.md, rounds riskiest first, ONE ROUND
PER CHAT, the recipe there. THE ONE EXCEPTION to "fix every bug": a Deep Check round FINDS AND PROVES ONLY; fixes wait
for "Deep Check: fix round N" (or named R-numbers). Every other bug review still fixes as it goes. "Show me the Deep
Check list" shows progress; findings R<round>-<n>.

**WHO MUST NOT? — ASKED BEFORE ANY NEW FEATURE OR CHANGE IS CALLED DONE** (owner): list who must NOT be able to see or
do it — another signed-in person on the same computer, someone not signed in, someone going straight to the cloud
functions, a stranger whose text is pasted or fetched in (a web page, a PDF, an AI answer) — and check each refusal in
EVERY place the thing appears (every screen, pop-ups, the Agent's answers, saved data, the cloud functions). Say in the
summary who was checked.

**THE SHORTCUT CHECK — CLAUDE HONEST AGAINST THE REQUEST** (owner): before any task is called done, before every merge
(auto pilot too), before answering a "how do I…?" question, and on "Shortcut check": (1) re-read the owner's words
VERBATIM, later ones too, and list every ask, marked Done · Partly · Not done · Done differently; (2) confess each
shortcut, yes/no with why — answered from code or memory instead of the real screen; guessed instead of checked or
asked; tested by reading code instead of running it; a place skipped (a screen, an empty state, a pop-up, the Agent,
the cloud functions); a check loosened or skipped; a placeholder or a part that only looks finished; the ask narrowed;
(3) a fresh helper given ONLY the owner's words and the actual change says if they match; (4) every gap is fixed
before "done" — a ruling only the owner can make is asked; (5) the report says it in BOLD: checklist, shortcuts,
fixed, waiting, or "no shortcuts found". A question is answered from the real screen as it is today, any doubt said.
Deep Check checks the app against its promises; this checks Claude against the request.

**BUGLOG.md — APPEND ONLY** with `cat >> ./BUGLOG.md <<'EOF' … EOF`; read it in slices (grep), never whole once large.

## NO NEW BANDS ON THE PAGE — ASK FIRST
NEVER ADD A BAND, STRIP, NOTICE, BANNER, CALLOUT OR TIP ON YOUR OWN INITIATIVE. If one looks needed, ASK — say what it
would say and why the screen cannot already say it. The least attention that does the job: transient confirmation →
inline state → a strip only where it changes what the reader can do → a blocking dialog only for a decision that
cannot proceed. Removing a band is a change too: a BUGLOG line and a sentence to the owner.

## DESIGN — THE PICKED DESIGN IS THE AGREEMENT
- For a DESIGN QUESTION: draw it first (one plain HTML page Artifact, real content, HaTi's tokens, light mode), the
  options named for their idea, one recommendation. The owner picks; only that is built. "Draw only" = no code.
- EVERY VISIBLE PART of the picked drawing is built. A PART THAT CANNOT BE BUILT AS DRAWN (no data behind it, a wall
  in the way) STOPS THE ROUND and is ASKED before anything merges.
- BEFORE A ROUND MERGES the owner gets drawn against built, every part ticked or named, with photos at their three
  screens; the merge waits for their yes.
- **EVERY REPORT SAYS, IN BOLD, WHERE IT WAS NOT BUILT AS DRAWN, AND WHY**; nothing left = said so.
- THE LOOK IS HaTi's: tokens from mkataba-clm docs/design/tokens.json (ground #F5F5F7, ink #1D1D1F, accent #1F4D3B,
  the st-* status pairs, corner 10px, Geist + Source Serif 4). LIGHT MODE ONLY. Money is never a big part of a page.

## HOW EVERY REPORT LOOKS (owner)
EVERY meaningful output (end of a build or fix, a Deep Check round, a progress update, a check's result) is SHORT,
plain English, no paths or code names. One sentence of what this was, then only the lights with lines:
**🟢 Done** · **🟡 Still to do** · **🔴 Failed** · **🔵 Your decision** (a question with its choices). Deep Check:
🟢 checked and sound, 🔴 each finding (R-number, one line), 🔵 "fix round N?". Must-says sit inside, one line each:
not built as drawn (bold), "Also fixed", who was checked, the Shortcut check.
**LAST LINE, ON ITS OWN**: `⚠️ ACTION NEEDED — MERGE: reply "merge it"` (what goes live), or `✅ Merged — nothing waiting`.

## Bug Fix Rules

1. DUPLICATION WARNING: This app draws the same UI in several places. Never assume a fix in one place fixes them all.

2. Before writing ANY code — a bug fix, a new feature, a refactor, or a cleanup — find every place the thing you are
changing appears. Do this thoroughly and internally. Do NOT list file paths or locations back to me; I don't need to
see them. Just make sure you have actually looked before you start.

3. Fix every place it appears. If you deliberately leave one alone, that decision must reach me in plain English —
never silently.

4. Testing rule: test where the USER looks, not where you edited: photos of the real screens at the three screens.

5. At the end, write a short plain-English summary for a non-developer: what you fixed, whether it is fixed everywhere
it appears, anything you deliberately left alone and why, and anything you were unsure about. No file paths, no line
numbers, no location lists — just plain sentences about what happened.

## HOW TO TEST HaTi BD
- The whole app is ONE file, index.html (over 1 MB): never read it whole — grep, then a slice.
- THE OWNER'S THREE SCREENS: about 1440×780, 1536×730, 1366×950. Every visual change photographed at ALL THREE before
  a merge, fit checked at the shortest. NOTHING SPILLS, SQUEEZES OR OVERLAPS.
- The libraries load from cdnjs, which the test browser cannot reach: serve local copies (npm pack react@18.2.0,
  react-dom@18.2.0, @babel/standalone@7.23.9, dompurify@3.0.6) through Playwright's page.route. Seed localStorage with
  a session and sample companies; never use the owner's real API keys.
- A Babel syntax error blanks the whole app: after every edit, load the page and check it draws with no console error.
