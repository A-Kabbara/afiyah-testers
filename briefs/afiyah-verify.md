# Mission: verify reported findings on Afiyah (round 2)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device, but IGNORE the goal in
personas.json. A first round of testers reported the claims below. Your job is to check the
claims listed under your persona id, one by one, and answer each with
**confirmed / not reproduced / unclear**, with screenshot numbers as proof.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated. Tabs: Home, Dhikr, Lock, Ilm, Explore.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` now holds for 2.5 seconds.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For every claim about Dinars, write down: balance before, the exact button text you
  tapped, the exact toast or banner text, balance after. Never guess a number: read it
  from the screenshot.
- Never enter a real e-mail. Do NOT submit the waitlist / join form. Do not use "Ask".
- Do not judge religious content.
- If the `scroll` command does nothing, use `swipe` (finger from low to high: e.g.
  `swipe 180 600 180 200`) before you report that a page does not scroll.
- Budget: about 45 actions. Check your claims in the order given. If you run out, say which
  claims you did not reach.
- Write everything under `results/<persona>/`. Nothing else.

## Claims per persona

### yusuf (iPhone SE)
- Y1. Onboarding "Hold to commit" cannot be completed. Go through onboarding WITHOUT Skip.
  At "Hold to commit", long-press the button. Does it fill and continue to Home? Is there a
  visible fill while holding?
- Y2. One du'a pays more than its label. From Home open the adhkar card ("Say them"), tap
  the counter for ONE du'a, go back. Record the four numbers (see Rules).
- Y3. A partly done adhkar set shows no progress on Home (the card still says "Say them +4").
- Y4. Finish the WHOLE adhkar set (keep tapping the counter until it ends; this is your main
  task, spend your budget here). Record the total paid and every toast. Does the total match
  what the card promised?
- Y5. After Y4, open Lock and try a paid 5-minute unlock. Does the price, the balance after
  and the countdown add up?

### maryam (Pixel 7, dark)
- M1. Onboarding "Hold to commit" (same check as Y1, without Skip).
- M2. Du'as cannot be saved. Find the du'a library (Ilm > Du'as, and anything under Dhikr).
  Open several du'as and look for a star, heart, bookmark or "save" control, and for a list
  of saved du'as. Report exactly where each is, or that none exists.
- M3. How many taps from Home to a specific du'a (e.g. before sleeping)? List the path.
- M4. The floating round "'Ilm" button covers other controls. On each Ilm sub-tab (Courses,
  Hadith, Seerah, Du'as), at the top and after one scroll, report every control it overlaps.
  Try to tap the control underneath: what happens?
- M5. No dark mode. Open Settings (gear, top right), open every row, and look for a theme or
  appearance setting. Report what exists.
- M6. The "ﷺ" sign after "Prophet Muhammad" shows as a box. Look at it on the first screen
  and in a hadith. Is it a readable sign or an empty box?

### ibrahim (iPhone 15 Pro Max, reduced motion)
- I1. Onboarding "Hold to commit" (same check as Y1, without Skip). With reduced motion on,
  is there any sign that the hold is progressing?
- I2. "Read it +2" pays 4. Ilm > Hadith > today's hadith > "Read it". Record the four numbers.
- I3. Then "Memorise it +3": complete the memorise flow if you can within ~12 actions.
  Record the numbers again.
- I4. Reload during the memorise flow: where do you land, what is kept, what is lost?
- I5. Terms of use: find it (Settings > App) and open it. Does it load and read well? Is
  there a way back to the app?
- I6. With reduced motion on, visit Home, Dhikr, Lock and Explore: does anything move on its
  own (pulsing heart, moving sky, confetti, spinning)?
- I7. The "ﷺ" sign (same check as M6, this is Safari/WebKit).

### bilal (Galaxy S24, increased contrast)
- B1. Double payment by tapping fast. Skip onboarding. On Ilm > Hadith > today's hadith, tap
  "Read it" TWICE as fast as you can. Record the four numbers. Compare with I2's expected
  result: a single tap is known to raise the balance by 4 (2 for the act + 2 for a daily
  quest). Did the double tap pay more than 4?
- B2. Try the same fast double tap on two other paying buttons (a dhikr set's last tap, a
  du'a counter). Any double payment?
- B3. Free unlocks: use "Need it now? 2 minutes, free" until it refuses. How many did you
  get, and what does the app say when they run out? Can you get more by reloading?
- B4. Lock tab scrolling: does the page scroll with a swipe? Can you reach every app row?
- B5. Paid unlock: earn at least 8 Dinars any way you like, then buy 5 minutes on one app.
  Record balance before and after and the countdown shown.
- B6. Reload on the Lock tab, the Ilm tab and Explore: which tab do you land on each time?

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: device line, then one section per claim id with the
   verdict (confirmed / not reproduced / unclear / not reached), screenshot numbers, the
   recorded numbers, and one sentence on what you saw. Then any NEW bug you met on the way
   (steps, actual, expected, severity).
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "Y2 confirmed: ...", "severity": "major", "screen": "Home", "screens": ["05", "06"]}]}`
   One entry per claim that is confirmed, plus one per new bug.
