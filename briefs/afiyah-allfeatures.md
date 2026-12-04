# Mission: Afiyah, every feature (one area per tester)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's or
tablet's browser where the site is already open. Use your persona's device and profile, but
your task is the AREA under your persona id below, not the goal in personas.json. Together
the six testers cover every page of the app, so stay in your area and go deep.

Afiyah is a web app for Muslims: worship, learning and intention earn Dinar coins (the
yellow pill at the top right shows the balance), and Dinars unlock screen time on the Lock
tab. Tabs: Home, Dhikr, Lock, Ilm, Explore. Settings is the gear at the top right. It is a
demo in the browser: the app lock is simulated, nothing on the device is really blocked.
Do not report that.

## On every page of your area
Open it, tap every control once (toggles, chips, tabs, arrows, rows, buttons), scroll to
its end, do `reload` once on it, and come back. For each page answer:
- Is it clear in one look what the page is for and what to do first?
- Does every control answer, and show its state? Is there always a way back?
- Does anything pay Dinars? If so: is the amount shown BEFORE the tap, does a message show
  it after, and does the balance match?
- After `reload`: are you on the same page, and is what you did still there?
- Is anything cut, overlapping, under the bottom bar, or badly laid out on THIS device?
- Words a new user would not understand, and whether the app explains them.
- What is missing that a person would expect on this page?
End your report with a score /10 for YOUR AREA ONLY and the three changes that would make
it a 10.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds (the intention hold in onboarding and the unlock
  button on the Lock tab are press-and-hold).
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Onboarding: tap "Skip", and "Skip tour" on Home. Your actions are for your area below.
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
- Budget: about 55 actions. Stop earlier only if the site breaks twice.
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

## aisha (iPhone 13): learning
The Ilm tab in full. Courses (open one course and one lesson). Hadith: today's hadith,
"Your collection" (open a family and a hadith), the hadith memorise ladder (start it, two
steps, leave). Seerah Path (one lesson to its end). Du'as: the library (two categories, open
a du'a, save it with the star, find it under Saved), "By heart". Ask (the round button on Ilm): ONE question only.

## hamza (Galaxy S9+): time and place
Prayer Times (every row and control), Qibla (the compass button at the top of Home), Wake
Alarms (Fajr / Tahajjud), the Deen Calendar (change month, tap day cells), Ramadan, "Your
Week" (the weekly recap, from the bars button beside the heart on Home), the Masjid finder
(it needs location: say what it shows without it). Look for these from Home, Explore and
Settings, and say where you found each. Report any time or number that contradicts another.

## idris (Galaxy A55): goals, the heart and Rijal al-Fajr
Rijal al-Fajr (the LAST tile on Explore > Deen: scroll down to it; start the forty, read the
rules, reload). The Heart's Room (tap the heart on Home: every decoration, every button).
Goals (Explore > Dunya): the Today, Deen and Dunya tabs, the three "hits", "Lock in", mark a
hit done, add a simple goal by hand if a plain form allows it, do NOT press anything that
builds a plan. Evening Reflection and Ponder (both on Explore > Deen). Family Circle,
Widgets, Leaderboard and Rewards are switched off for launch: do not look for them. On each
page: is it clear what it is for, what is real and what is a sample, and does it ask for
anything a cautious user would not want to give?

## khadija (iPad Mini): Settings and the Qur'an
First Settings > Appearance > Text size "Large". Then every page of Settings, top to
bottom: tap every toggle, chip and row once and put it back. Then the Qur'an (Explore or
Home): the surah list, "All surahs", a short surah in Focus, Continuous and Mushaf views,
the reading settings (the gear in the reader: every option), size chips, Next / Previous,
going from one surah to the next, and the summary message when you leave the reader.

## omar (Pixel 5, dark phone): Lock and Dhikr in depth
Dhikr tab: every phrase chip and "More", a full set of 33 (long-press counts), what the
page says after it pays, "Reset count", the garden or trees if shown, the adhkar row.
Lock tab: every fold ("Now", "Kept for you", Athan Lock). A free 2-minute unlock. A paid
unlock if you have 8 Dinars (move the time slider, each reason, the hold). What an unlocked
app's row shows and what happens when its time ends (wait or reload). Athan Lock: turn it
on, "Preview", leave the prayer screen with the Emergency button, turn it off. Also
Settings > Appearance > "Dark at night" and "Dynamic": say what changes.

## zainab (iPhone 14 Pro): Home and Explore
Home, top to bottom: the greeting row, the heart, the day strip, the level strip, every
fold ("Now", "Later today", "Done today"), every card's two buttons, "Skip for now" and
what it does to the list. Then Explore: both tabs (Deen and Dunya), open EVERY tile once,
say in one line what each page is, and come back. List tiles that open the wrong page, the
same page as another tile, or nothing. Also the "install the app" prompt if it appears.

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
