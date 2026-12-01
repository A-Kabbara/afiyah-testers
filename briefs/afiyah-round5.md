# Mission: Afiyah round 5 (short fix check)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device, IGNORE the goal in
personas.json. Answer each claim under your persona id with **fixed / still there /
unclear** and screenshot numbers.

Afiyah is a web app for Muslims: worship earns Dinar coins (yellow pill, top right), and
Dinars unlock screen time on the Lock tab. The lock is simulated. Tabs: Home, Dhikr, Lock,
Ilm, Explore. This is a test copy: Privacy, Terms, "Ask" and the waitlist do not work on
it, and a 404 for `manifest.json` is expected. Do not report those.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.

## Rules
- Skip onboarding ("Skip"), and "Skip tour" on Home.
- Take a screenshot after EVERY action and look at it before the next one.
- Read every number and text from the screenshot, never guess. A toast stays about 4
  seconds: take the screenshot right after the tap.
- Do not judge religious content. Never enter an e-mail.
- Budget: about 30 actions. Write everything under `results/<persona>/`.

## yusuf (iPhone SE)
- S1. Earn at least 8 Dinars: open Lock, tap an app, tap "A du'a from the library" under
  "Ways to earn", then "Today", then "Said it" on three du'as. Record each toast and the
  balance. Each toast total must equal the balance change. Is the quest banner spelled
  "Tick 3 du'as at their time" (with the apostrophe)?
- S2. Open Lock and tap Snapchat. Scroll the sheet to the end. Exact text of the count
  line under "Keep it locked"? Fixed = it names the app, like "Snapchat: 0 of 3 Dinar
  unlocks used today · up to 15 min each".
- S3. Buy 5 minutes of Snapchat (choose an intention, wait for the green button to say
  "Hold to unlock", long-press it). Balance before and after, countdown.
- S4. Tap the now-unlocked Snapchat row. Fixed = a message appears that says the app is
  open and will lock itself again (before, the tap did nothing).
- S5. Wait is not needed: instead open Instagram's sheet and scroll to the end. Its count
  line must name Instagram and say 0 of 3 (the count is per app). Then, if Snapchat locks
  again during your test (5 minutes), open its sheet: the line should say "Snapchat: 1 of
  3". If you run out of actions before that, write "not reached".

## ibrahim (iPhone 15 Pro Max, reduced motion)
- T1. Ilm > Du'as, scroll to the end, open "Du'a library". Open a category that is NOT in
  the first row of the grid (scroll the grid down first, e.g. "Travel" or "Sleep"). Inside
  the category scroll down once. Tap the top-left back arrow. Fixed = you land on the
  library grid AT ITS TOP: the search box and the "Saved" button are visible without
  scrolling.
- T2. In a category, tap the star on a du'a. Record the toast. Tap "Saved" (go back to the
  grid first if needed): is the du'a listed? Tap the top-left back arrow: do you land on
  the grid at its top?
- T3. Lock: tap an app with balance 0, scroll the sheet to the end. Exact text of the two
  lines under "Keep it locked"? Fixed = the first names the app ("<App>: 0 of 3 Dinar
  unlocks used today").
- T4. Use "Need it now? 2 minutes, free" once. Then tap the unlocked app's row. Fixed = a
  message says the app is open now and locks itself again.
- T5. With reduced motion on, did anything in T1-T4 slide, pulse or move on its own?

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: device line, one section per claim id with the verdict,
   screenshot numbers and the recorded texts and numbers. Then any NEW bug (steps, actual,
   expected, severity).
2. `results/<persona>/findings.json`:
   `{"score": 8, "issues": [{"title": "S2 still there: ...", "severity": "minor", "screen": "Lock", "screens": ["05"]}]}`
   One entry per claim that is NOT fixed, plus one per new bug. An empty list is fine.
