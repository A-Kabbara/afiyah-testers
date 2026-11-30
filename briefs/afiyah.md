# Mission: test Afiyah as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). PLATFORM=web: you drive a phone's browser where the
site is already open.

Afiyah is a web app for Muslims: worship, learning and intention earn Dinar
coins, and the coins unlock screen time on social apps. It has onboarding, then
five areas: Home, Worship (dhikr and du'as), Lock, Learn (hadith, Qur'an,
Seerah) and Explore. It is a demo in the browser: the app lock is simulated,
nothing on the phone is really blocked. Do not report that as a bug.

Goal: find bugs, dead taps, broken layouts and confusing moments, and report
them precisely and verifiably. Play the persona honestly, but stay a tester.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...;
  positions in CSS pixels). It also prints the address, how far the page is scrolled and
  what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- Drop-down: `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Some controls are press-and-hold (the intention hold in onboarding, unlock chips): use
  `long-press`. If a hold cannot be completed with the tools, say so once and move on.
- Never enter a real e-mail or phone number. Do NOT submit the waitlist / join form.
- The "Ask" feature and the goal plan call a paid AI service: send at most ONE question
  and create at most ONE goal in the whole test.
- Religious content (Qur'an, hadith, du'a wording, rulings) is reviewed separately: do not
  judge whether it is correct. Do report text that is cut off, overlapping, unreadable,
  shown as boxes, or Arabic that renders left to right or with broken letters.
- A blocked step is a finding, not the end of the test. Write it down, then try what a real
  user would (scroll, go back, another button), one change at a time.
- Before you report that a setting does nothing, leave the screen, open it again and look.
- Budget: about 30 actions, then write the report. Stop earlier only if the site breaks
  twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. First launch and onboarding until Home. Is it clear what the app is and what to do first?
2. The persona's goal (personas.json, `goal`).
3. Earning and spending: do one act that pays Dinars, check the balance changes, then try
   to unlock an app on the Lock tab. Do the numbers add up?
4. Layout on THIS device: cut text, buttons under the bottom tab bar or browser bars,
   horizontal scroll, dark mode contrast, anything that moves with reduced motion on.
5. State: reload the page mid-task. Is progress kept? Does the back button behave?
6. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls on the screenshot. Report each kind once: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Onboarding", "screens": ["05", "06"]}]}`
