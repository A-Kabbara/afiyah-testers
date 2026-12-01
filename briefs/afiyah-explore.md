# Mission: Afiyah deep look at one area

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's
browser where the site is already open. Use your persona's device and profile, but your
task is the AREA listed under your persona id below, not the goal in personas.json.

Afiyah is a web app for Muslims: worship and learning earn Dinar coins (the yellow pill at
the top right shows the balance), and Dinars unlock screen time on the Lock tab. The lock is
simulated: nothing on the phone is really blocked, do not report that. Tabs: Home, Dhikr,
Lock, Ilm, Explore. Settings is the gear at the top right.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds.
- Drop-down: `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Onboarding: tap "Skip", and "Skip tour" on Home, unless your area says otherwise.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail or phone number. Do NOT submit the waitlist / join form. Do not
  type in "Ask" and do not create a goal plan (both call a paid service).
- Do not judge religious content (Qur'an, hadith, du'a wording, rulings). Do report text
  that is cut off, overlapping, unreadable, shown as boxes or as raw codes like `&#146;`.
- A report must be something you SAW. Before you report "missing" or "does nothing":
  scroll the screen to its end, try `swipe` if `scroll` does nothing, wait 2 seconds and
  look again, and look in Settings. Say what you tried.
- The test tool cannot do two taps at the same instant and a swipe can select text: do not
  report those two things.
- Budget: about 45 actions. Stop earlier only if the site breaks twice.
- Write everything under `results/<persona>/`. Nothing else.

## Areas

### yusuf (iPhone SE): Dhikr tab and the first Dinars
1. Dhikr tab: complete one full dhikr set with the counter (33 taps or whatever it asks;
   you may tap fast). What does it pay, what do the toasts say, does the balance match?
   Is there a "first win" card, and does its button lead where it says?
2. Try the other dhikr chips in the row (scroll the row sideways). Does a second set pay
   again today? Is that explained?
3. Anything on the Dhikr tab below the counter: open it, check it, come back.
4. Home: every card and row on Home from top to bottom. Tap each once: does it open what
   its label says? Does Back return to Home at the same place?
5. Small screen: text cut, buttons under the tab bar, sideways scroll.

### maryam (Pixel 7, dark): Settings and Explore
1. Settings: open EVERY row, one by one. For each: does it open, is the text readable, does
   the back arrow return to the Settings list? Change Appearance to "Dark at night" and to
   "Dynamic": what changes on Home? Is any text unreadable in a dark state? Set text size
   to "Extra large": visit Home, Dhikr, Lock, Ilm: anything cut or overlapping? Set it back
   to Normal.
2. Explore tab: open EVERY tile once. For each: does it load, what is it, is anything
   broken, does Back return to Explore?
3. Leave every setting as you found it.

### ibrahim (iPhone 15 Pro Max, reduced motion): Ilm in depth
1. Ilm > Hadith: read today's hadith ("Read it"), then "Memorise it": go through the
   memorise flow as far as you can in about 12 actions. Is there always a way to close or
   leave? What does it pay and does the balance match the toast?
2. Ilm > Seerah: open the path, open the first chapter, go through a few steps. Layout,
   cut text, Back.
3. Ilm > Courses: open a course and the first lesson. Does it play or read? Back.
4. Qur'an reader (find it on Home, Ilm or Explore): open Al-Fatihah and one long surah.
   Scroll. Is the Arabic whole and right to left? Does reading pay, and is that explained?
5. Glossary: open it, tap two words.
6. With reduced motion on: note anything that moves on its own.

### bilal (Galaxy S24, increased contrast): Lock in depth and trying to break things
1. Lock tab from top to bottom: every row, fold and tile, including "Athan Lock". Open
   each, read it, come back. Is anything cut or confusing?
2. Earn 13+ Dinars (Lock > tap an app > "A du'a from the library" > Today > "Said it" x3).
   Buy 5 minutes of one app. Then try to buy the SAME app again while it is open, and a
   second app with the Dinars left. Do the numbers and messages make sense each time?
3. Move the minutes slider to 10 and 15: do the prices on the chips change, and does the
   sheet say clearly when you cannot afford it?
4. "Keep it locked": tap it. What happens, what message?
5. Reload the page while an app is unlocked: is the countdown kept? Is the balance kept?
6. Tap the browser `back` on Home, on Lock with a sheet open, and inside a du'a card: does
   each do something sensible (close the sheet or card first)?
7. Try anything else you think could get free Dinars or free minutes. Report what worked.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - Device line and a 5-line summary of what you covered and what you did not reach.
   - Issues, most severe first. For each: screenshot number(s), exact steps, actual result,
     expected result, severity (blocker / major / minor / cosmetic), and how sure you are
     (seen clearly / seen once / not sure).
   - What worked well (3 lines).
   - The persona's opinion in their own words and a score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Lock", "screens": ["05", "06"]}]}`
