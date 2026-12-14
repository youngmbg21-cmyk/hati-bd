# DEEP CHECK — HaTi BD's bug review, one part at a time

Brought over from HaTi's own Deep Check (owner, 14 Dec 2026). Its code name is **DEEP CHECK**, so it is never mixed up
with everyday bug reviews (those still fix every bug as they go). HaTi BD is checked in ROUNDS, one part of the app
per round, riskiest first. Every round follows THE SAME RECIPE, so nothing is skipped and any new chat can carry on
where the last one stopped.

**THE ONE EXCEPTION:** inside Deep Check, a round FINDS AND PROVES ONLY — it does NOT fix. Fixes come when the owner
says so. Everywhere outside Deep Check, "fix every bug" stands.

**How the owner starts a round:** "Deep Check: round N" (find and prove, no fixes).
**How the owner gets the fixes:** "Deep Check: fix round N", or "Deep Check: fix R1-1 and R1-3".
**How the owner sees progress:** "Show me the Deep Check list".
**Finding numbers:** R<round>-<n> (R1-1, R1-2 …).

---

## THE RECIPE — every round, in this order

**ONE ROUND PER CHAT.** A crowded chat is where loose ends hide.

0. **Get ready.** Bring the branch up to `origin/main`. Read this file and CLAUDE.md. Never read index.html whole.
1. **Write down the PROMISES.** In plain English, what this part promises ("my saved companies are never shown to
   another person who signs in on this computer", "a company the AI invents is never shown as real"). Show the list at
   the top of the report.
2. **Find EVERY PLACE each promise lives:** every screen that draws it, pop-ups and drawers, empty states, the Agent's
   answers, what is saved in the browser, and the cloud functions.
3. **Hunt the LOOSE ENDS.** Does every button do what it says and land where expected? Does something start and never
   finish? Does a count on a door match the list behind it? Does a failure say why and what to do next? Do old words,
   buttons or screens linger after a change? Does it hold at the owner's three screens?
4. **PROVE each finding.** A suspicion is not a finding: exact steps ("do this, then this goes wrong") or a script
   that shows it. What cannot be proved is listed as "Not proved", never fixed blind.
5. **DO NOT FIX.** Each proved finding gets a number, how serious it is (Serious · Medium · Small), and one plain
   sentence on what the fix would be and whether it needs the owner's decision.
6. **FRESH EYES.** A second helper that did not do steps 1–5 reviews the same part on its own (given the promises and
   the code, NOT the findings), looks for what was missed and challenges each finding.
7. **REPORT** to the owner, short and plain (CLAUDE.md's traffic lights). Write the findings into the Round log below
   and BUGLOG.md under "Deep Check round N — found, not yet fixed". Mark the round ◐.
8. **THE FIXES — only on "Deep Check: fix round N".** Each fix at the ROOT CAUSE, in EVERY place it appears; fresh
   eyes check the fixes; photos at the three screens for anything visible; a "Fixed" line in BUGLOG.md; round ☑.

---

## THE ROUNDS — riskiest first

Status: ☐ not started · ◐ found, waiting for fixes · ☑ fixed (date, pull request)

### Group 1 — Safety
| # | Round | What it covers | Status |
|---|---|---|---|
| 1 | AI keys | Where the Anthropic, OpenAI and Gemini keys are kept, who can read them, the cloud function that saves them, what is sent with each AI call | ☐ |
| 2 | Signing in and whose data | The session, each person's saved data kept apart on a shared computer, signing out clears what it should | ☐ |
| 3 | Outside text on screen | AI answers, fetched pages, pasted text and PDFs in the Document Vault shown safely (cleaned before drawing) | ☐ |

### Group 2 — Finding leads
| # | Round | What it covers | Status |
|---|---|---|---|
| 4 | Pilot Finder and ICP Scan | The search, the fit score, results kept, saving a company | ☐ |
| 5 | Pain Signals, Decision Makers, Partners | The three other searches, the same card and save in every place | ☐ |
| 6 | Honest AI answers | No invented company, person, quote or source shown as real; a failed or cut-short answer is said, never blank | ☐ |

### Group 3 — Working the leads
| # | Round | What it covers | Status |
|---|---|---|---|
| 7 | Pipeline | Stages, moving a card, counts per stage, nothing lost on a move | ☐ |
| 8 | Saved companies and contacts | One record per company, the same facts on every screen, delete and undo | ☐ |
| 9 | Warm Intros | The introduction search, saved contacts, paths shown | ☐ |
| 10 | Calendar | Dates, events, today's date read correctly | ☐ |

### Group 4 — The overview pages
| # | Round | What it covers | Status |
|---|---|---|---|
| 11 | Home and Control Tower | Every number matches the list behind it; goals; the funnel | ☐ |

### Group 5 — Tools
| # | Round | What it covers | Status |
|---|---|---|---|
| 12 | HaTi Agent | What it reads, what it may change, failures said | ☐ |
| 13 | Document Vault | Upload, reading PDFs, size limits said | ☐ |
| 14 | Settings and profile | Profile, keys, what each setting changes | ☐ |

### Group 6 — The look
| # | Round | What it covers | Status |
|---|---|---|---|
| 15 | Fit and finish | Light mode everywhere, HaTi's tokens, nothing spills or overlaps at the three screens, empty states | ☐ |

---

## ROUND LOG

(Nothing yet.)
