# Mission: Afiyah round 4 (last fix check + a fresh look)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated: nothing on the phone is really blocked, do not report that. Tabs: Home, Dhikr,
Lock, Ilm, Explore.

This is a test copy of the app. The Privacy and Terms pages, the "Ask" feature, the goal
plan and the waitlist form do not work on it: do not test them and do not report them. A
404 for `manifest.json` is also part of the test copy.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For every claim about Dinars, write down: balance before, the exact button text you
  tapped, the exact text of every toast or banner, balance after. Read numbers from the
  screenshot, never guess.
- Never enter a real e-mail. Do not type in "Ask".
- Do not judge religious content (Qur'an, hadith, du'a wording). Do report text that is cut
  off, overlapping, unreadable or shown as boxes.
- If the `scroll` command does nothing, try `swipe` (finger from low to high, e.g.
  `swipe 180 600 180 200`) before you report that something does not scroll.
- Before you report that a feature is missing, look for it in Settings (gear, top right)
  and scroll the screen you are on to its end.
- Budget: about 40 actions.
- Write everything under `results/<persona>/`. Nothing else.

## yusuf (iPhone SE) and bilal (Galaxy S24): fix check
IGNORE the goal in personas.json. Skip onboarding ("Skip", then "Skip tour" on Home).
Answer each claim with **fixed / still there / unclear** and screenshot numbers.

- L1. Open Lock and tap an app while your balance is 0. Scroll the sheet to its very end.
  Report the exact text of every small grey line under the "Keep it locked" button.
  Fixed = TWO separate lines are readable there: one that counts Dinar unlocks ("Dinar
  unlocks today: 0 of 3 used · up to 15 min each") and one about the free 2-minute unlock.
- L2. Earn at least 8 Dinars (Du'as page > Today > "Said it" on three du'as is the
  fastest; record the numbers for each tap and check that each toast total equals the
  balance change).
- L3. Open Lock and tap an app again. Without scrolling: are the three intention chips
  fully visible? Is anything visible UNDER the bottom button row? (Expected: chips whole,
  nothing under the buttons.)
- L4. Scroll that sheet slowly to the end in two steps, with a screenshot at each step.
  At every step: is the bottom button row flush with the bottom of the sheet, with no
  strip of other content showing beneath it? At the end: are the two grey lines of L1
  both readable?
- L5. Buy 5 minutes (choose an intention, then long-press the green button). Do price,
  balance after and countdown add up? Open the same app's sheet again after the purchase,
  if you can: what does the Dinar-unlock line say now? (Expected: "1 of 3 used".)
- L6. bilal only: use "Need it now? 2 minutes, free" three times (other apps), then open a
  locked app: report both grey lines. Can the two be mistaken for one counter?

## maryam (Pixel 7, dark) and ibrahim (iPhone 15 Pro Max, reduced motion): fresh look
Play your persona from personas.json as a real NEW user: go through onboarding WITHOUT
Skip (at "Hold to commit" use long-press), then follow your persona's goal (leave out the
privacy and terms pages).
Find bugs, dead taps, broken layouts and confusing moments. Check on the way:
1. Is it clear what the app is and what to do first?
2. Do one act that pays Dinars: does the toast match the balance change?
3. Ilm tab: the round "'Ilm" button is in the top bar. Does anything overlap? Does every
   row and chevron on Ilm > Du'as react to a tap?
4. Du'a library: find a du'a, save it (star), find it again under "Saved", go back with
   the top-left arrow. Does each step land where you expect?
5. Layout on THIS device: cut text, buttons under the bottom tab bar, sideways scroll,
   anything that moves on its own with reduced motion on.
6. Reload once in the middle of a task: what is kept and what is lost?

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - Device line.
   - yusuf / bilal: one section per claim id with the verdict, screenshot numbers, the
     recorded numbers and texts.
   - maryam / ibrahim: a 5-line summary, then issues, most severe first. For each:
     screenshot number(s), steps, actual result, expected result, severity
     (blocker / major / minor / cosmetic). Then the persona's opinion: would they keep the
     app? score /10.
   - Everyone: any NEW bug met on the way.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Lock", "screens": ["05", "06"]}]}`
   One entry per claim that is NOT fixed, plus one per bug. An empty list is fine.
