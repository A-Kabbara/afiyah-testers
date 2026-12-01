# Mission: Afiyah round 7 (fix checks, then a deep look at one area)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device and profile, but your
task is the list under your persona id below, not the goal in personas.json.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated: nothing on the phone is really blocked, do not report that. Tabs: Home, Dhikr,
Lock, Ilm, Explore. Settings is the gear at the top right.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Onboarding: tap "Skip", and "Skip tour" on Home, unless your list says otherwise.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail or phone number. Do NOT submit the waitlist / join form. Do not
  type in "Ask" and do not create a goal plan.
- Do not judge religious content. Do report text that is cut off, overlapping, unreadable,
  shown as boxes or as raw codes.
- A report must be something you SAW. Before you report "missing" or "does nothing":
  scroll the screen to its end, try `swipe` if `scroll` does nothing, wait 2 seconds and
  look again. Say what you tried.
- Budget: about 45 actions.
- Write everything under `results/<persona>/`. Nothing else.

## Known and decided: do NOT report these
- A tab reopens at the scroll position you left it (by design). Re-tapping the tab goes to the top.
- The app is Light by default even on a dark phone (Settings > Appearance has the choice).
- Privacy and Terms open as plain light pages in a new tab.
- "Mushaf" view says coming soon. The Masjid finder needs your location.
- Seerah narration starts by itself. The "Well done" sheet is followed by a "One more?" sheet.
- The test tool cannot tap twice at the same instant, and a swipe can select text.
- `scroll` not moving a page while `swipe` does.

## yusuf (iPhone SE)
Fix checks first (answer fixed / still there / unclear, with screenshot numbers):
- A1. Dhikr tab: complete one full set (33 taps), then open "Today's garden" below the
  counter. Fixed = the line under "1 tree · a full set plants one" no longer says "Plant
  your first tree" (it should say the first tree is planted).
- A2. Home > tap the heart. Fixed = the page title "The Heart's Room" is readable in full
  (it may use two lines), not cut to "The Heart's ...".
- A3. Home > "Today's pondering" (or Explore > Ponder) > open it. Fixed = the Arabic lines
  do not overlap and no single letter sits alone on its own line.
- A4. Lock: with fewer Dinars than 16, tap an app and move the slider to 10 min. Fixed = a
  line under "Trade 16 ... for 10 min" says how many more Dinars you need.
Then your area: **Explore tab on a small phone.** Open EVERY tile once. For each: does it
load, is any text cut or under the tab bar, does the top-left back arrow return to Explore?

## maryam (Pixel 7, dark)
Play a real NEW user: go through onboarding WITHOUT Skip (long-press at "Hold to commit").
Your goal: say your morning or evening adhkar and save one du'a for later.
- B1. From Home open the adhkar set and say FIVE du'as. Fixed = the green band at the top
  shows a running total like "5 of 25 · 5 Dinars earned". Leave the set: does the final
  toast total equal what the balance went up by?
- B2. Find where to save a du'a. Ilm > Du'as: fixed = "Du'a library" is near the TOP of
  that page (above "Your collection"). Open it, open a category, star a du'a, find it
  under "Saved", come back with the top-left arrow.
- B3. Explore > Evening Reflection. Fixed = the title "Evening Reflection" at the top is
  light and readable on the dark page.
- B4. Reload the page while you are on the Ilm tab. Fixed = you come back to Ilm, not Home.
- B5. Everything that confused you as a new user on the way: list it with screenshots.

## ibrahim (iPhone 15 Pro Max, reduced motion)
- C1. Ilm > Hadith > "Read it", then "Memorise it". Fixed = the "How do you want to
  memorise?" sheet has a "Not now" link, and it closes the sheet.
- C2. Settings > Learning > Glossary. Read the first sentence. Fixed = it no longer tells
  you to tap dotted words on this page (it says words elsewhere in the app are tappable).
- C3. Reload on the Lock tab and on Explore. Fixed = you land on the same tab each time.
Then your area: **Home, top to bottom, and the pages behind it.** Tap every card, row and
button on Home once (prayer times, calendar, weekly, family, widgets, goals, whatever is
there). For each: does it open what its label says, is the page whole, does Back return to
Home at the same place? With reduced motion on, note anything that moves on its own.

## bilal (Galaxy S24, increased contrast)
- D1. Lock > tap an app > under "Ways to earn" read the du'a row. Fixed = it no longer
  promises "+1 Dinar each" (it should say the amount varies). Tap it.
- D2. On Du'as > Today, on the first "Say it now" card tap "Open", then use the counter
  button at the bottom of the card until it is done, and close the card. Record the
  numbers. Fixed = it paid ONCE (the amount on the card's badge), the card left "Say it
  now", and it cannot be paid again with "Said it".
- D3. Lock tab, "Athan Lock" row: fixed = its subtitle is not cut off, and when you open
  it the sentence "In this web version the lock works inside Afiyah..." appears only once
  on the page.
- D4. Open an unlock sheet right after another action that showed a toast (for example
  "Keep it locked" on one app, then tap another app at once). Fixed = no old toast covers
  the buttons of the new sheet.
Then your area: **try to get Dinars you should not get.** Dhikr set: reload in the middle
and at the end, repeat a set, switch chips mid-set. Hadith "Read it": reload and read
again. Du'a library: star, open and count the same du'a twice, go Back and repeat. The
'Ilm button quiz (top bar on Ilm): answer, close, reopen. Report exact numbers for
anything that pays twice.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - Device line and a 5-line summary of what you covered and what you did not reach.
   - One section per fix check with the verdict, screenshot numbers, texts and numbers.
   - Issues from your area, most severe first. For each: screenshot number(s), exact steps,
     actual result, expected result, severity (blocker / major / minor / cosmetic), and how
     sure you are (seen clearly / seen once / not sure).
   - The persona's opinion in their own words and a score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Lock", "screens": ["05", "06"]}]}`
   One entry per fix check that is NOT fixed, plus one per issue.
