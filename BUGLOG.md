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
