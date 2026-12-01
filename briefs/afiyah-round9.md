# Mission: Afiyah round 9 (fix checks, then a full new-user run)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated: nothing on the phone is really blocked, do not report that. Tabs: Home, Dhikr,
Lock, Ilm, Explore. Settings is the gear at the top right.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail. Do NOT submit the waitlist / join form. Do not type in "Ask"
  and do not create a goal plan.
- Do not judge religious content.
- A report must be something you SAW. Before you report "missing" or "does nothing":
  scroll the screen to its end, try `swipe` if `scroll` does nothing, wait 2 seconds.
- Budget: about 45 actions. Write everything under `results/<persona>/`.

## Known and decided: do NOT report these
- A tab reopens at the scroll position you left it. Re-tapping the tab goes to the top.
- The app is Light by default even on a dark phone (Settings > Appearance has the choice).
- "Mushaf" view says coming soon. The Masjid finder needs your location.
- Onboarding ends on the Dhikr tab.
- In an adhkar set the band "6 of 25" is the du'a you are ON, not how many you said.
- Prayer Times rows keep an empty space at the left for a tick.
- A toast covers the content under it for about 4 seconds.
- A long page title may use two lines on a small phone.
- On yusuf's iPhone the test browser draws Qur'an Arabic without its small vowel marks and
  with odd line breaks. That is the test browser, not the app.
- The test tool cannot tap twice at the same instant, and a swipe can select text.

## yusuf (iPhone SE)
Skip onboarding ("Skip", then "Skip tour").
- E1. Ilm > Du'as > "Du'a library" > open a category. Fixed = only ONE back arrow is
  visible (top left, in the top bar; none on the picture), and it returns to the grid.
- E2. Home or Explore > Prayer Times. If the Location line says "Standard times": fixed =
  a sentence under "Asr time" says that standard times are a fixed table and that the
  method and Asr time apply once you use your location. Tap "Hanafi" and report what
  changes.
Then do the full new-user run below (start it from where you are; you already skipped
onboarding).

## bilal (Galaxy S24, increased contrast)
Go through onboarding WITHOUT Skip (long-press at "Hold to commit"), then do the full
new-user run below.

## The full new-user run (both)
Do these in order, like someone using the app for the first day:
1. Home: is it clear what to do first?
2. Say three du'as at their time (Ilm > Du'as > Du'a library > Today, or the Home rows).
   Each toast total must equal the balance change.
3. Do one dhikr set on the Dhikr tab. Toast and balance.
4. Read today's hadith (Ilm > Hadith). Toast and balance.
5. Lock: buy 5 minutes of one app. Price, balance, countdown. Read the count lines at the
   end of the sheet. Tap the open app's row.
6. Save a du'a with the star and find it under "Saved". Come back with the top-left arrow.
7. Reload once on the Lock tab: tab kept, balance kept, countdown kept?
8. Anything on the way that was confusing, broken, cut off or slow.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: device line; yusuf's E1 and E2 with verdicts (fixed /
   still there / unclear); then one short section per step 1-8 with what you saw, numbers
   and screenshot numbers; then issues, most severe first (steps, actual, expected,
   severity, how sure). End with the persona's opinion and a score /10.
2. `results/<persona>/findings.json`:
   `{"score": 8, "issues": [{"title": "...", "severity": "minor", "screen": "Lock", "screens": ["05"]}]}`
