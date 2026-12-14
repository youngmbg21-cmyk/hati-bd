# HaTi BD — Bug log

Append only. One line per bug found or fixed: date, what was wrong, what was done.

## 14 Dec 2026 — the L+S facelift (light HaTi look)
- Fixed: the app started in dark mode for some people; HaTi BD is now light only and the Dark switch is gone (drawing has none).
- Fixed: the profile card's "Settings →" did nothing; it now opens Settings.
- Fixed: the phone menu had no counts beside screens; it now shows the same counts as the desktop menu.
- Fixed: on ICP Scan the "complete your profile" note sat inside one tab only; it now stands above both tabs like the other screens.
- Fixed: the menu's Pipeline count and the Pipeline heading counted companies from hidden screens; they now count only visible ones.
- Fixed: a Calendar event from Decision Makers opened the Pipeline (and set ICP's tab) instead of Decision Makers' saved list.
- Fixed: the Pipeline's Value view showed "$0 a day", "? days" and "Effort ?" when nothing was estimated; now hidden, or "Not estimated".
- Fixed: Contacts sorted "hot" contacts as if they were cold (0 was read as "no value").
- Fixed: Copy on a saved warm-intro in the Vault copied raw computer code; it now copies readable text.
- Fixed: the Vault and Contacts lists lost the chosen row's highlight after a search changed the list.
- Fixed: printing from the Warm Intros page and the Vault's warm-intro copy did not clean the AI's text before printing (the pop-up did); all three now clean it the same way.
- Fixed: opening a screen from the menu kept the last screen's scroll place, so it opened part-way down; every screen now opens at its top.
- Fixed: the Warm Intros page, its pop-up and the Vault copy each drew warm paths their own way; one shared drawing now serves all three.
- Correction to the line above about the Dark switch: the picked drawing DOES show a "Dark" button. It was removed anyway because HaTi BD's rules say light mode only. Reported to the owner as not built as drawn.
- Fixed: Calendar cells lost the company name and most steps came out grey; the company now comes first and calls, emails and follow-ups have their colours. The month also ends with next month's first days.
- Fixed: Calendar said "N upcoming" while counting late steps; it now says "N late · N upcoming · N done", and the side list says "Late, and the next 7 days" when late steps are in it.
- Fixed: Home's "Reschedule" only opened the Calendar, which cannot move a date. It now opens "Move this step" filled in, and saving replaces the late step.
- Fixed: Pop-ups, sign-in and first setup still wore the old look (gradients, emoji titles, ALL CAPS labels, gold chips). All now in HaTi's look, sentence case.
- Fixed: Four print buttons each built their own old indigo page, three of them copies of the warm-intro page, and put AI words into the page unescaped. One shared print in HaTi's look now serves all; the warm-intro page is one drawing, with every word escaped.
- Fixed: Pilot readiness showed a red 0/100 and empty boxes when the AI's answer had no score. It now says it could not read a score and offers Try again.
- Fixed: The round assistant button covered the last row of long pages and the Vault's document; pages now leave room under it.
- Fixed: Control Tower's last funnel band is solid green, Settings' screen icons sit in grey tiles, the Agent welcome sits below the waves, and the Vault's warm-intro "You" box now shows your name — all as drawn.
- Fixed: On a phone, Home's rows had no buttons; they now show the row's action and Open under the words.

## Lead-finding improvements (14 Dec 2026)
- Fixed: Saving the same company twice was possible when its name was written slightly differently ("Nordvik Logistik AB" and "Nordvik Logistik"), on all five search screens and the Agent's Save all. One name match now guards every save.
- Fixed: Removing a company left its open Calendar steps behind, so Home kept listing them as overdue for a company no longer in the Pipeline. They now go with it; done ones stay as history.
- Fixed: On app start each search list quietly dropped results already saved, using a different rule from the screen, so a company "already in your Pipeline" appeared after a scan and vanished after a refresh. The list now keeps it, marked.
- Fixed (Deep Check of this build): Pipeline List view lacked the last touch, Follow up and the pilot; a pilot with no goals could never get any; "Open in Pipeline" did not land on the card; the found count disagreed with the tab; emails sent before this change never got their next step; the weekly news check would have run without web search on ChatGPT/Gemini (now Claude only, said in Settings); a finished pilot read "Week 8 of 8"; a paying pilot later removed counted as lost; "Never" from a Saved tab did not hide the company from that screen's Found list.
- Fixed (Shortcut check): an older result with no words kept from its page showed the AI's own one-line summary in quote marks, as if read on the page; it now says "AI's summary:". The pilot sheet missed a check-in booked by hand in the Calendar; it now lists it.

## The retired AI model and the grey menu (14 Dec 2026)
- Fixed: every Claude feature failed (Weekly digest, Morning brief, searches, Agent, news check) because the model it asked for, Claude Sonnet 4.5, was retired by Anthropic on 30 Nov 2026. Now Claude Sonnet 5.5 (owner's pick), with its thinking kept at the lowest setting so answers fit as before; a refusal or a mid-stream error is now said instead of an empty answer.
- Fixed: the Gemini choice asked for gemini-2.0-flash, shut down by Google on 1 Jun 2026; now gemini-3.5-flash, with room for its thinking.
- Fixed: locked menu items and Home's "Start a search" cards did nothing when pressed and said why only on hover, without naming what was missing. A press now opens Settings on the first missing item; the hover names every missing item.
- Fixed (Deep Check): the HaTi Agent's router sent a ChatGPT or Gemini key to Anthropic whenever a message was unclear (refused, so chat replies never came). The router now asks the chosen provider with its own key.
- Fixed (Deep Check): a long web search that paused part-way ended the scan with half an answer; it now carries on. Answers have twice the room, and a cut-short answer is said in the log.

## Warm Intros kept nothing (14 Dec 2026)
- Fixed: on the Warm Intros page, pressing a Pipeline company always asked the AI again (paid, and a wait) and the answer was lost on leaving. The answer is now kept on the company's Pipeline card — the same place the card's pop-up already kept it — and shown at once with the day it was found; only "Look again" or a typed search asks again.
- Fixed: pressing another company while one was still loading could draw the first company's answer under the second's name. Only the newest request now draws; the earlier answer is still kept on its own card.
- Fixed: the card pop-up saved a search for a different typed target onto this card. Now it keeps only answers about the card's own company.
- Changed: the page's "Save analysis" button (it saves a copy to the Document Vault) now reads "Save to Vault", as on Home.
- Fixed (Deep Check): the "Warm intro" pop-up on the finder screens never saw a company's kept answer and kept nothing; every door to it now opens on the company's Pipeline card when it is in the Pipeline.
- Fixed (Deep Check): a typed search for a Pipeline company ran without the company's details and replaced its better answer; it now runs with the card. Two cards whose names read alike could share one answer; a list press now uses its own card.
- Fixed (Deep Check): pressing a company while "Look again" ran for it drew the old answer and lost the date; that press now waits. The "found" date reads the answer itself, so a sync does not drop it. The pop-up's "last run" date follows its newest answer.
- Fixed (Deep Check): with no AI key, the error showed under the previous company's answer. The HaTi Agent read the target as "[object Object]" and never saw the kept answers; it now names the company and reads every kept answer on the cards.
- Fixed: a warm-paths answer with no route found no longer raises a company's fit score; the Vault copy no longer stores the answer twice.

## "Analysis failed: Unexpected token '\'" (14 Dec 2026)
- Fixed: when the AI wrote a value with stray backslashes (\"cold\") or a trailing comma, Warm Intros, the Warm intro pop-up, Pilot readiness and both product-profile fillers gave up with "Analysis failed". One shared reader now repairs these small slips; if it still cannot read the answer it asks the AI once more to resend the same content cleanly, and says so plainly if that fails too. The finder screens' and the Agent's list readers use the same repairs (the Agent's scan used to show zero results silently).

## Deep Check of the "not valid JSON" fix (14 Dec 2026)
- Fixed: the error told people to "Press Look again", a button most of those screens do not have; Pilot readiness also told them to check their AI key when the key was fine. Each screen now gives its own way forward.
- Fixed: an answer cut short at its length limit was sent back to the AI to "fix", which made it invent the missing end. A cut-short answer is now said as cut short, never retried (all three AI providers report it).
- Fixed: a retry that came back about something else was accepted. It must now carry the fields the screen expects.
- Fixed: the list searches (Pilot Finder, Partners, Decision Makers, Pain Signals, ICP Scan, Value, the weekly signal check, the Agent's scans) got the repairs but not the one retry. They now ask once more too.
- Fixed: the Agent's two plan readers and its router used a bare reader, so a small slip silently dropped to the fallback plan. They now use the repairing reader.
- Fixed: a value written as \"cold\" next to a correctly quoted sentence needed a retry; a narrower repair now fixes it on the spot.
- Fixed: if the retry itself failed (busy, 429), the raw error showed with no word that it was a retry. It now says so.

## Warm Intros: Highlights + signposts (14 Dec 2026, the owner's pick)
- Built: the route line now carries a short label ("no confirmed link", or who the link runs through); the full route words sit under each person in Key contacts as "🔗 How to reach them", with "💡 Why them" beside; sections carry an emoji; the AI marks at most two key phrases a text in colour (green opening, amber timing, red caution, violet another way in) and names/numbers in bold. Old answers keep working (no colour, label from the first sentence).
- Fixed on the way: the route sentence could only be read by hovering (cut off with "…" on the line). The printed page and "Copy" read the same words, with the marks drawn in print and taken out of copied text; the Agent reads plain words.
- Deep Check fixes: route words after "no link" in the same sentence were lost from the screen (now kept under the person); marks inside marks showed raw; "Dr." and "e.g." split the first sentence; the odd "how, below" label is gone (old answers show their first sentence, every word kept below); a caution keeps its red before other colours; highlights print in colour; Copy and Print say "How to reach them" with the line's label; warmth badges line up; phone rows keep the badge beside the person; the AI is told never to nest marks.

## Warm answers stored apart from the Pipeline (14 Dec 2026, the owner's ask)
- Built: warm intro answers now live in their own place — on this computer apart from the Pipeline, and in the cloud one document per company — so the Pipeline's single cloud document no longer grows with every answer (the cloud refuses a document over 1 MB). Old answers on cards move over by themselves on the next load or cloud sync; a removed card takes its answer with it; another device's newer answer wins.
- Safety: if the cloud refuses the new documents, the Pipeline carries the answers as before, so nothing is lost.
- Deep Check fixes: an answer now leaves the Pipeline's cloud copy only once its own cloud copy is confirmed (written, or read back from the cloud); if the cloud cannot be read or refuses, the Pipeline keeps carrying it, for every answer, every session. Answers written onto cards by a device still on the old app are taken in and moved to their own home. Answers of companies deleted elsewhere are cleared on the next sign-in. A card with no id and no name keeps its answer on the card.
