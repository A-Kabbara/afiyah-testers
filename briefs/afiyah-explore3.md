# Mission: Afiyah round 8 (fix checks, then a deep look at one area)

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
- Onboarding: tap "Skip", and "Skip tour" on Home.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail or phone number. Do NOT submit the waitlist / join form. Do not
  type in "Ask" and do not create a goal plan (do not press a button that builds a plan).
- Do not judge religious content. Do report text that is cut off, overlapping, unreadable,
  shown as boxes or as raw codes.
- A report must be something you SAW. Before you report "missing" or "does nothing":
  scroll the screen to its end, try `swipe` if `scroll` does nothing, wait 2 seconds and
  look again. Say what you tried.
- Budget: about 45 actions.
- Write everything under `results/<persona>/`. Nothing else.

## Known and decided: do NOT report these
- A tab reopens at the scroll position you left it. Re-tapping the tab goes to the top.
- The app is Light by default even on a dark phone (Settings > Appearance has the choice).
- Privacy and Terms open as plain light pages in a new tab.
- "Mushaf" view says coming soon. The Masjid finder needs your location.
- Seerah narration starts by itself. The "Well done" sheet is followed by a "One more?" sheet.
- Onboarding ends on the Dhikr tab.
- In an adhkar set the band "6 of 25" is the du'a you are ON, not how many you said.
- Prayer Times rows keep an empty space at the left for a tick.
- A toast covers the content under it for about 4 seconds.
- On the iPhone personas (yusuf, ibrahim) the test browser draws Qur'an Arabic without its
  small vowel marks and with odd line breaks. That is the test browser, not the app.
- The test tool cannot tap twice at the same instant, and a swipe can select text.
- `scroll` not moving a page while `swipe` does.

## yusuf (iPhone SE)
Fix check: Ilm > Du'as > "Du'a library" > open a category. Fixed = only ONE back arrow is
visible (top left, in the top bar), and it returns to the library grid.
Then your area: **time and calendar pages on a small phone.** Find and open each of these
(from Home, Explore or Settings): Prayer Times, Wake Alarms (Fajr / Tahajjud), the Deen
Calendar, Ramadan, the Weekly recap. On each page: tap every control once (toggles, chips,
arrows, day cells), scroll to the end, and come back. Report cut or wrapped text, controls
under the tab bar, toggles that do not show their state, pages with no way back, and any
number or time that contradicts another one on the same page.

## maryam (Pixel 7, dark)
Fix check: Home > open the adhkar set > leave it again with the back arrow. Then Du'as >
Today: tap "Open" on the first "Say it now" card, press the counter until done, close the
card. Fixed = that du'a has LEFT "Say it now" and the line "N of 7 today" went up by one.
Then your area: **people and goals.** Find and open: Family Circle, Be Up (the Fajr
circle), the leaderboard or friends page, Goals and Islamic Goals (look, add a simple goal
by hand if a plain form allows it, but do NOT press anything that builds a plan with AI),
the Heart's Room, Widgets. On each: is it clear what it is for, does every button answer,
is there a way back, is anything cut, and does anything ask for information a cautious
user would not want to give?

## ibrahim (iPhone 15 Pro Max, reduced motion)
Your area: **memorising.**
1. Ilm > Du'as > "Memorise it" on the first du'a. Go through the whole trainer for one
   short du'a (as far as about 20 actions take you). At each step: is it clear what to do,
   can you go back or leave, is text cut, does anything move on its own (reduced motion is
   on)? What does it pay at the end, and does the toast match the balance?
2. Leave in the middle of a second du'a and come back: is your place kept?
3. Ilm > Hadith > "Your collection": open a family, open a hadith, start "Memorise it",
   choose "Not now" on the first sheet, then start again and choose "The English meaning".
   Do two steps, then leave with the back arrow. Where do you land?
4. Reload on the Hadith page: do you come back to the Ilm tab?

## bilal (Galaxy S24, increased contrast)
Fix check: Du'as > Today > first "Say it now" card > "Open" > counter until done > close.
Fixed = the card left "Say it now", "N of 7 today" went up, and the balance rose once by
the badge amount.
Then your area: **extra large text with increased contrast.** Settings > Appearance > text
size "Extra large". Then visit, top to bottom: Home, Dhikr (do 5 taps), Lock (open an
unlock sheet and scroll it to the end), Ilm (all four sub-tabs), Explore, Settings (every
page), the Du'a library (a category and one open du'a card). On each: text that is cut,
overlapping or pushed off the screen, buttons you cannot reach, labels that no longer fit
their button. Also note any text whose contrast is too low to read. Set the text size back
to Normal at the end.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - Device line and a 5-line summary of what you covered and what you did not reach.
   - The fix check with its verdict (fixed / still there / unclear), screenshot numbers,
     texts and numbers.
   - Issues from your area, most severe first. For each: screenshot number(s), exact steps,
     actual result, expected result, severity (blocker / major / minor / cosmetic), and how
     sure you are (seen clearly / seen once / not sure).
   - The persona's opinion in their own words and a score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Lock", "screens": ["05", "06"]}]}`
   One entry per fix check that is NOT fixed, plus one per issue.
