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
