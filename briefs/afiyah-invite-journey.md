# Mission: a friend's invite to Rijal al-Fajr (preview with sample friends)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's or tablet's
browser where the site is already open. Use your persona's device and profile, but your task is
the AREA under your persona id below, not the goal in personas.json.

Afiyah is a web app for Muslims. **Rijal al-Fajr** is a small group of friends (2 to 6) who each
log the dawn prayer (Fajr) every morning, with an optional photo of their prayer mat, and see
who is up. The group has three tabs: **Today**, **Board** and **Chat**.

The story of this run: a friend called Bilal sent you a link on WhatsApp. You tapped it. The
site is open on that link now, and a sheet "You are invited to pray Fajr together" is on the
screen. You have never used Afiyah. Judge the whole journey from that sheet to being a working
member of the group: joining, notifications, seeing what your friends did today, the chat, and
inviting someone yourself.

The site is in PREVIEW mode: a stand-in runs inside this browser with four SAMPLE friends
(Bilal, Yusuf, Musa, Ibrahim) in a group called "Fajr brothers". A yellow line says so. Do not
report that the friends are samples, that the sign-in code is shown on the screen, that no
e-mail arrives, or that no real notification arrives.

## The journey (everyone)
1. The invite sheet: read it. On an iPhone it first asks you to add Afiyah to the Home Screen;
   you cannot do that here, so tap "Continue in Safari without pings".
2. Create the account on the sheet: type your persona's made-up e-mail, "Send me a code", type
   the 6-digit code shown in the yellow line, "Sign in", then a first name and "Save".
3. Tap "Join the group". If "Turn on pings" is offered, tap it. Then "Open the group".
4. If the app's welcome appears, tap "Skip", then "Skip tour". The group should open by itself.
   If it does not, Home has a row "Fajr brothers": tap it.
5. In the group: each friend's row shows what they did today (Dinars earned, hadith, streak).
   "Your settings in this group" (bottom of the card) has the switches.

## The rules of the feature (so you can tell a bug from a rule)
- "Log yours to see theirs": until YOU have logged today's Fajr, friends' times and photos for
  today are hidden. Their day's numbers (Dinars, hadith, streak) are always visible.
- How you log depends on the clock: inside the Fajr window a press-and-hold button "Hold to log
  Fajr"; after sunrise a button "Prayed it after sunrise? Log it" (tap twice), or "Log my Fajr"
  on your own row in the group (tap twice). Before dawn there is neither: say so and go on.
- A ping never says who is up: "A friend is up for Fajr". That is deliberate.
- Do not judge the religious side. Do judge whether each screen is clear, kind and easy.

## Judge every screen against these nine laws (name the law when you report)
1. Jakob: does it work like apps you already use (sheets, tab bar, share, chat)?
2. Hick: is there ONE obvious main button on the screen, or several fighting?
3. Fitts: is the main button big and near the thumb (bottom), not small or at the top?
4. Von Restorff: does the one thing that matters look different from the rest?
5. Doherty: does something change within half a second of every tap?
6. Miller: is anything asking you to hold more than a few things in your head at once?
7. Goal-gradient: can you see how far along you are, and how close to done?
8. Aesthetic-usability: does it look cared for? Anything cramped, misaligned, cut off?
9. Peak-end: does the journey END on a good moment (joining, the first look at the group)?
End with a score /10 for the journey, one line per law (pass / weak / fail and why), and the
three changes that would make it a 10.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (NN = 01, 02...).
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- `long-press` holds for 2.5 seconds (the intention hold in onboarding and the unlock
  button on the Lock tab are press-and-hold).
- Type: `python3 scripts/web/type.py "text"` (tap the field first).

## Rules
- If the app's own welcome appears after the invite sheet closes: tap "Skip", and "Skip tour" on Home.
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- For anything about Dinars write down: balance before, the exact button text, the exact
  text of every toast or banner, balance after. Read numbers from the screenshot. A toast
  stays about 4 seconds: take the screenshot right after the tap.
- Never enter a real e-mail or phone number. Where this brief asks you to sign in, type the made-up address given under your persona (it ends in @example.com): the preview sends no e-mail. Do NOT submit the waitlist / join form. You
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

## aisha (iPhone 13): the invited friend, first time (e-mail: aisha@example.com)
Do the journey slowly and say where you hesitated and which words you did not understand
(Rijal al-Fajr, pings, Dinars, streak). Read the iPhone "Home Screen" steps before you tap
"Continue in Safari without pings": would you manage them alone? After joining, explain back
in your own words what you joined, what the group sees about you, and what happens tomorrow.

## hamza (Galaxy S9+): two-minute visits (e-mail: hamza@example.com)
Count taps: from the invite sheet to "You are in"; from there to seeing the group; from Home to
the group next time (look for the row on Home); to send "Assalamu alaykum" in Chat. Then tap
"Invite" in the group: what link and text do you get, is "Copy link" or "Share" obvious, and
would you know what your friend will see? Anything slower than it needs to be?

## idris (Galaxy A55): leave half-way, reload, come back (e-mail: idris@example.com)
On the invite sheet tap "Not now": where are you, and can you find the invite again (Explore >
Deen > Rijal al-Fajr, the account card)? `reload` in the middle of the account step, after the
code is sent, and after joining. Sign out (Settings > "My profile") and sign in again: is the
group still there, does the Home row come back? Type the invite code FAJR40 by hand in the
"Invite code" box of a second group attempt. Use Back at every step.

## khadija (iPad Mini): reading comfort on a tablet (e-mail: khadija@example.com)
Look at the invite sheet on a tablet: size, position, wasted space. After joining, set Settings
> Appearance > Text size "Large" and look at the group card, each friend's row with its numbers,
the settings switches, the Chat and the Home row. Text too small or cut, buttons hard to hit,
anything that no longer fits.

## omar (Pixel 5, dark phone): what did my friends do today? (e-mail: omar@example.com)
After joining: read each friend's row. What can you tell about their day, and is it the right
amount? Earn something yourself (Dhikr tab: finish one short set; Ilm tab: read today's hadith),
come back to the group and check your own row changed. Is it motivating or is it pressure? What
is missing to compare in a good-natured way? Look at the Board and the Home row too.

## zainab (iPhone 14 Pro): cautious about privacy (e-mail: zainab@example.com)
Before creating the account, read the invite sheet: is it clear what the group will see, and
who started the group? After joining open "Your settings in this group": switch "Share my day's
numbers" off and say what changed; find "Hide me in this group" and the pings switch. Is it
clear a ping never names anyone? Open Settings > "My profile": how to sign out or delete the
account (do NOT confirm the delete: one tap only). List what worried you and what reassured you.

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
