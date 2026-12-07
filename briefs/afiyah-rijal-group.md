# Mission: Rijal al-Fajr, the friend group (preview with sample friends)

You are a QA tester with ONE persona id (PERSONA). PLATFORM=web: you drive a phone's or tablet's
browser where the site is already open. Use your persona's device and profile, but your task is
the AREA under your persona id below, not the goal in personas.json.

Afiyah is a web app for Muslims. This run is about ONE feature: **Rijal al-Fajr**, where a small
group of friends (2 to 6) each log the dawn prayer (Fajr) every morning, with an optional photo
of their prayer mat. The group has three tabs: **Today** (who is up, their time and photo, a
"Du'a" or a heart for each), **Board** (this week's mornings out of 7, the flame for mornings in a
row, the road to 40) and **Chat**.

The site is open in PREVIEW mode: accounts are not switched on yet, so a stand-in runs inside
this browser with four SAMPLE friends (Bilal, Yusuf, Musa, Ibrahim) in a group called "Fajr
brothers". A yellow line says so. Their photos are drawn patterns marked SAMPLE. Do not report
that the friends are samples, that the code is shown on the screen, or that no e-mail arrives.

## How to get in (everyone, about 8 actions)
1. Onboarding: tap "Skip", then "Skip tour" on Home.
2. Explore tab > Deen > scroll to the LAST tile, "Rijal al-Fajr" > "Start my 40".
3. Scroll down to the card "Sign in to keep your log and join friends". Type your persona's
   made-up e-mail and tap "Send me a code". The preview shows the 6-digit code in a yellow line
   on the same card: type it and tap "Sign in". Then type a first name and tap "Save".
4. You are now in the group "Fajr brothers". Scroll up: the group card is above "Your log".
5. Your profile is at Settings (the gear) > "My profile".

## The rules of the feature (so you can tell a bug from a rule)
- "Log yours to see theirs": until YOU have logged today's Fajr, friends' times and photos for
  today are hidden and the card says "2 friends are up. Log yours to see who."
- How you log depends on the clock. Inside the Fajr window (dawn to sunrise) there is a
  press-and-hold button "Hold to log Fajr" (long-press). After sunrise the card "Today's Fajr"
  has a button "Prayed it after sunrise? Log it": tap it twice. Before dawn there is neither:
  then say so and test everything else.
- Nobody is ever shown as having missed a morning. A friend who has not logged is just a grey
  name. Report any wording that shames or ranks someone as a failure.
- Do not judge the religious side (whether a ranking of prayer is appropriate): the owner has
  that question with a scholar. Do judge whether the screen is clear, kind and easy.

## On everything you touch
Is it clear in one look what it is and what to do? Does every control answer and show its
state? Is anything cut, overlapping, under the bottom bar, or badly laid out on THIS device?
What would make your persona invite two friends tonight, and what would stop them?
End with a score /10 for this feature and the three changes that would make it a 10.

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

## aisha (iPhone 13): first time, knows little (e-mail: aisha@example.com)
Go through "How to get in" slowly and say where you hesitated and which words you did not
understand (Rijal al-Fajr, the forty, flame, made up, du'a). Then log today's Fajr, look at
Today again, send one "Du'a" and one heart, open a friend's photo, and read the Board.
Explain back, in your own words, what the Board is showing. Is it kind?

## hamza (Galaxy S9+): two-minute visits (e-mail: hamza@example.com)
Time yourself in actions: from opening the app, how many taps to see who is up today? To
send a du'a? To write "Assalamu alaykum" in the Chat? Then tap "Invite": what happens, what
text or link do you get, and would you know what to do with it? Is anything slower than it
needs to be? Is the group card too far down the page?

## idris (Galaxy A55): leave half-way, reload, come back (e-mail: idris@example.com)
After joining: `reload` on each tab (Today, Board, Chat) and say where you land. Type half a
chat message and reload. Open a friend's photo and reload. Tap "Leave group" (it asks for a
second tap), then join again with the invite code FAJR40 in the "Invite code" box. Start a
second group of your own ("Start a group"), switch between the two, leave it. Sign out (the account card, or
Settings > "My profile"), sign in again with the same e-mail and code: is your group still
there? Use Back at every step.

## khadija (iPad Mini): reading comfort on a tablet (e-mail: khadija@example.com)
First Settings > Appearance > Text size "Large". Then join and look at every part at that
size: the group card, the three tabs, a friend's photo opened, "Your log" (the four-week
grid: tap a green day), the account card. Text that is too small or cut, buttons that are
hard to hit, wasted space, anything that no longer fits.

## omar (Pixel 5, dark phone): the game (e-mail: omar@example.com)
You like streaks and winning. After joining and logging: study the Board. What exactly would
you chase tomorrow? Is it clear who is ahead and why (this week out of 7, the flame, the bar
to 40)? What does "first up" mean and would you race for it? What is missing for a group of
friends to compete in a good-natured way? Also the team numbers at the top ("3 of 6 up today",
"mornings together"): do they pull you in? Try Settings > Appearance > "Dark at night".

## zainab (iPhone 14 Pro): cautious about privacy (e-mail: zainab@example.com)
Before signing in, read the account card: is it clear what is shared and with whom? After
joining: what can the group see about you, and when? Take or choose NO real photo. In Chat,
open the "…" on someone's message and on your own: Report, Delete. Leave the group. Look for
a way to hide yourself, to delete your account, to see who is in the group before joining.
Also open Settings > "My profile": is it clear what is saved where, and how to sign out or
delete the account (do NOT confirm the delete: one tap only, then leave it)?
List anything that would worry a careful user, and anything that reassured you.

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
