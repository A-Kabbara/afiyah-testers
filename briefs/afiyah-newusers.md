# Mission: use Afiyah as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id
you were given). PLATFORM=web: you drive a phone's or tablet's browser where the site is
already open. Play the persona honestly: their patience, their knowledge, their goal. But
stay a tester: write down what you see.

Afiyah is a web app for Muslims: worship, learning and intention earn Dinar coins (the
yellow pill at the top right shows the balance), and Dinars unlock screen time on the Lock
tab. Tabs: Home, Dhikr, Lock, Ilm, Explore. Settings is the gear at the top right. It is a
demo in the browser: the app lock is simulated, nothing on the device is really blocked.
Do not report that.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds (the intention hold in onboarding and the unlock
  button on the Lock tab are press-and-hold).
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Go through onboarding as your persona would (a patient persona reads it, an impatient one
  taps Skip). Say which you did.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail or phone number. Do NOT submit the waitlist / join form. You
  may send at most ONE question in "Ask" (the round "'Ilm" button on the Ilm tab) and you
  must not create a goal plan.
- Religious content (Qur'an, hadith, du'a wording, rulings) is reviewed separately: do not
  judge whether it is correct. Do report text that is cut off, overlapping, unreadable or
  shown as boxes or raw codes.
- A report must be something you SAW. Before you report "missing" or "does nothing":
  scroll the screen to its end, try `swipe` if `scroll` does nothing, wait 2 seconds and
  look again, and look in Settings. Say what you tried.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real
  user would, one change at a time.
- Budget: about 45 actions. Stop earlier only if the site breaks twice.
- Write everything under `results/<persona>/`. Nothing else.

## Known and decided: do NOT report these
- A tab reopens at the scroll position you left it. Re-tapping the tab goes to the top.
- The app is Light by default even on a dark device (Settings > Appearance has the choice).
- Privacy and Terms open as plain light pages in a new tab.
- "Mushaf" view says coming soon. The Masjid finder needs your location.
- Onboarding ends on the Dhikr tab. Seerah narration starts by itself.
- In an adhkar set the band "6 of 25" is the du'a you are ON, not how many you said.
- Prayer Times rows keep an empty space at the left for a tick.
- A toast covers the content under it for about 4 seconds.
- A long page title may use two lines on a narrow screen.
- On the Safari (WebKit) devices the test browser draws Qur'an Arabic without its small
  vowel marks and with odd line breaks. That is the test browser, not the app.
- The test tool cannot tap twice at the same instant, and a swipe can select text.
- `scroll` not moving a page while `swipe` does.
- The free 2-minute unlock on the Lock sheet needs no hold (by design). Dhikr pays once a day (by design).
- The Home tour restarts if the page is reloaded during it.
- The salawat sign after the Prophet's name drawn as a small pictogram (test browser font).

## New since the last run: look at these on your way
- Home has a strip under the greeting: level, a bar to the next level, the streak, and
  the Dinars earned today. Is it clear? Do its numbers match the balance pill and the toasts?
- On the Dhikr tab a `long-press` on the circle keeps counting (about 4 counts per
  long-press). Use it to finish a set faster. Does the count and the payout stay right?
- A `reload` in the middle of onboarding should carry on at the question you were on.
  Patient personas: try it once.
- On a tablet the app should fill the height and use a wider column.
- The Dhikr tab shows a few whole phrase chips and a button at the right that opens the full list.
- The Lock tab should state the price ONE way: 8 Dinars buy 5 minutes.
- A `reload` on a page opened from a tab (Daily Hadith, Qur'an, Settings) should return to that page.
- A `reload` while reading a surah should return to that surah; inside a Settings page, to that page.
- The Lock tab's bar counts toward 5 minutes ("3 of 8 Dinars for 5 min") and then says how many
  minutes are ready. App rows say "5 to 15 min a time". Is any wording on the Lock tab still unclear?
- When you tap Done inside a du'a, a message with the Dinars should show at the top of the du'a.
- Home's "Done today" list (under the Now card, once you have earned something) ends with a row for
  everything not listed above it. Does the list now add up to "+N today"?
- The unlock sheet names the price per reason ("8 Dinars to reply or post, 10 to browse"). Clear?
- While the first-day tour is open on Home, a tap on a tab in the bottom bar should leave the tour
  and open that tab.
- The answer chips in onboarding are larger now. On a tablet, Large and Extra large text step up further.
- Explore > Deen tab has a tile "Rijal al-Fajr" at the bottom of the tab: log Fajr before sunrise and
  build a streak toward 40 mornings. Open it, tap "Start my 40", and say whether it is clear what it
  is, what the 40 means and how the streak works. Logging only works between Fajr and sunrise, so
  you will most likely see the closed state: that is expected. Friend groups are not built yet.
- The Dhikr tab has a row under the counter that opens the morning or evening adhkar set.
  Can you find it, and does it open the set?
- On day one, after a du'a, the hadith and a dhikr set are all done, a one-time WELCOME GIFT tops the
  balance up to 24 Dinars. A banner and a message announce it, and Home's "Done today" lists it.
  A small dialog ("A welcome gift", with a "Got it" button) opens over the screen at that moment. Did you see it? The gift is only for people who finish onboarding (not Skip),
  and only if the balance is under 24 at that moment.
- If you switched Athan Lock ON, it takes over the screen when the next athan time arrives in your
  test clock. That is what the feature does: it is not a bug. Say whether the app warned you clearly
  enough when you switched it on.
- Your test browser has NO camera, so the prayer-mat scan cannot work here. That is the test
  set-up, not the app: do not report it.

## What to do
1. First launch and onboarding until you can use the app. Is it clear what the app is and
   what to do first, FOR YOUR PERSONA?
2. Your persona's goal (personas.json, `goal`). This is the main part: spend most of your
   actions on it.
3. On the way, check: do the Dinar toasts match the balance? Does every button you tap
   answer? Can you always go back? Is anything cut, overlapping, under the bottom bar, or
   badly laid out on THIS device?
4. Words: list every word or sentence your persona would not understand, and whether the
   app explained it (a dotted underline means a word can be tapped for its meaning).
5. Would your persona come back tomorrow? What is the ONE thing that would make them stay,
   and the ONE thing that would make them delete it?

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - Device line and a 5-line summary: what you did, how far you got with the goal.
   - Issues, most severe first. For each: screenshot number(s), exact steps, actual result,
     expected result, severity (blocker / major / minor / cosmetic), and how sure you are
     (seen clearly / seen once / not sure).
   - Layout problems on this device (same format, shorter).
   - Words the persona did not understand.
   - What worked well (3 lines).
   - The persona's opinion in their own words: stay or delete, the one thing each way,
     score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Onboarding", "screens": ["05", "06"]}]}`
