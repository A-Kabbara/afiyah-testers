# Mission: check that reported bugs are fixed on Afiyah (round 3)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device, but IGNORE the goal in
personas.json. Earlier rounds found the problems below. A fix was made for each. Your job
is to check the claims listed under your persona id, one by one, and answer each with
**fixed / still there / unclear**, with screenshot numbers as proof. Be strict: "fixed"
needs a screenshot that shows it.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated. Tabs: Home, Dhikr, Lock, Ilm, Explore.

This is a test copy of the app. The Privacy and Terms pages and the "Ask" feature do not
work on it: do not test them and do not report them.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Onboarding: tap "Skip" where it is offered. If you reach "Hold to commit", long-press it.
  If a tour starts on Home, tap "Skip tour".
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For every claim about Dinars, write down: balance before, the exact button text you
  tapped, the exact text of EVERY toast or banner you see, balance after. Never guess a
  number: read it from the screenshot. A toast stays about 4 seconds, so take the
  screenshot right after the tap.
- Never enter a real e-mail. Do NOT submit the waitlist / join form. Do not type in "Ask".
- Do not judge religious content.
- If the `scroll` command does nothing, use `swipe` (finger from low to high: e.g.
  `swipe 180 600 180 200`).
- Budget: about 45 actions. Check your claims in the order given. If you run out, say which
  claims you did not reach.
- Write everything under `results/<persona>/`. Nothing else.

## Claims per persona

### yusuf (iPhone SE)
- Y1. Home did not show progress on a part-said adhkar set. On Home find the adhkar card
  ("Morning adhkar" or "Evening adhkar", button "Say them"). Note the line under its title
  (e.g. "25 du'as"). Open it, complete TWO du'as with the counter button, go back to Home.
  Fixed = the line now reads like "2 of 25 du'as".
- Y2. The toast at the end of an adhkar set did not match the balance. Open the set again
  and finish ALL of it (this is your main task). Record the balance before you start, every
  toast and banner, and the balance when you are back on Home. Fixed = the number in the
  LAST toast (it may say "includes N quest reward") equals what the balance went up by
  during this sitting. If a separate banner names a quest reward, that amount must already
  be inside the last toast's number.
- Y3. On the Lock tab, the unlock sheet cut an intention chip in half behind the "Keep it
  locked" button, and a strip of other rows showed BELOW that button. With at least 8
  Dinars, open Lock and tap an app. Fixed = the three intention chips ("Reply to messages",
  "Post content", "Just browsing") are all fully visible without you scrolling, and nothing
  is visible under the "Keep it locked" button row.
- Y4. On the same sheet, scroll to the end. Report the exact text of the small grey lines
  at the bottom. Fixed = one line clearly counts Dinar unlocks ("Dinar unlocks today: 0 of
  3 used") and the other clearly counts the free 2-minute unlocks, so they cannot be read
  as one counter.
- Y5. Buy 5 minutes: do price, balance after and countdown add up?

### maryam (Pixel 7, dark)
- M1. The round "'Ilm" button floated over the lists on the Ilm tab and took taps meant for
  rows. Open Ilm. Where is the "'Ilm" button now? Fixed = it sits in the top bar (left of
  the yellow Dinar pill), does not overlap the title or the pill, and nothing floats over
  the list. Check on the Courses and Du'as sub-tabs, at the top and after one scroll.
- M2. On Ilm > Du'as, tap the chevron at the right end of each row of "Your collection"
  (especially "Home & masjid"). Fixed = each row expands; the 'Ilm panel does NOT open.
- M3. Tap the "'Ilm" button in the top bar once. Does the panel open? Close it with the X.
  Do not type.
- M4. Saving a du'a was hard to find. Ilm > Du'as > "Du'a library". Fixed = next to the
  search box there is a button with a star AND the word "Saved". Open a category, tap the
  star on a du'a row: record the toast. Then open that du'a (tap its name, then "Open" if
  shown): is there a star at the top of the full du'a card, and is it filled? Close the card.
- M5. Back from a du'a category went to the Ilm tab instead of the library. Inside a
  category, tap the back arrow at the TOP LEFT of the screen (top bar). Fixed = you land on
  the library grid of categories, still on the Du'as page. A second tap on it may leave
  the page: that is correct.
- M6. Tap "Saved". Is the du'a you starred listed? Tap the top-left back arrow: where do
  you land? (Expected: the library grid.)
- M7. A locked row gave no feedback. On the Du'as page tap "Today", scroll to "Later
  today" and tap a row whose time has not come (e.g. "Before sleep"). Fixed = a message
  says when it opens AND the du'a text that opens is visible above the bottom tab bar.

### ibrahim (iPhone 15 Pro Max, reduced motion)
- I1. "Read it" said +2 but the balance rose by 4. Ilm > Hadith > today's hadith > "Read
  it". Record the four numbers and EVERY toast text. Fixed = every toast you see gives a
  total that equals the balance change, and names its parts (e.g. "2 ... + 2 quest
  reward"). If the balance rises by exactly what a single toast says, that is also fixed.
- I2. The "'Ilm" button (same check as M1, this is Safari/WebKit): is it in the top bar on
  Ilm, with no overlap, and gone from the top bar on Home, Dhikr, Lock and Explore?
- I3. On Ilm > Courses scroll to the "Glossary" link and tap it. Fixed = the Glossary
  opens (nothing covers the link).
- I4. Back from a du'a category (same check as M5).
- I5. Locked "Later today" row (same check as M7).
- I6. With reduced motion on: does the top-bar "'Ilm" button, the unlock sheet on Lock, or
  an opened du'a row move, slide or pulse on its own? Report what you see.

### bilal (Galaxy S24, increased contrast)
- B1. A du'a said at its time showed "+4" while the balance rose by 6. Open the Du'as page
  (Ilm > Du'as > "Du'a library" or the Home timeline), tap "Today". Under "Say it now" tap
  "Said it" on THREE du'as, one at a time. For each one record balance before, every toast
  and banner text, balance after. The third one completes a daily quest. Fixed = for each
  tap, the toast total equals the balance change; on the quest one the toast names both
  parts (e.g. "+6 Dinars: 2 ... + 4 quest reward").
- B2. Tap "Said it" twice as fast as you can on a fourth du'a. Did it pay twice?
- B3. Lock tab: tap an app. Report the small grey lines at the bottom of the sheet (same
  check as Y4). Then use "Need it now? 2 minutes, free" three times (on different apps if
  needed) and report the exact text shown when none are left. Fixed = the free-unlock line
  and the Dinar-unlock line cannot be read as one counter.
- B4. With at least 8 Dinars, open the unlock sheet (same check as Y3 on this phone): are
  all intention chips fully visible, and is anything visible under the bottom button row?
- B5. Regression sweep: visit Home, Dhikr, Lock, Ilm and Explore once each. Report
  anything that looks broken, overlapping or cut off, especially in the top bar.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: device line, then one section per claim id with the
   verdict (fixed / still there / unclear / not reached), screenshot numbers, the recorded
   numbers and texts, and one sentence on what you saw. Then any NEW bug you met on the
   way (steps, actual, expected, severity).
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "Y2 still there: ...", "severity": "major", "screen": "Home", "screens": ["05", "06"]}]}`
   One entry per claim that is NOT fixed, plus one per new bug. An empty list is fine.
