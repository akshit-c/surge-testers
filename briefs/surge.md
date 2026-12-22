# Mission: test SURGE as a real new member

SURGE ranks every athlete inside their own gym on one verified strength number
(MFS, 0 to 1000). This build runs in demo mode: no server, every screen is fed
by built-in demo data. You play ONE persona from personas.json (your PERSONA id)
on an iOS Simulator where the app is installed and open.

## Tools (only these)
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). If iOS asks to paste from
  "CoreSimulatorBridge", tap Allow Paste: that alert comes from the tool, not the app.

## Rules
- Screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use `<persona>@example.com`.
- Refuse location, notifications and Health permission prompts the first time they appear,
  then carry on: the app must still work. A blocked step is a finding; try what a real user
  would, one change at a time.
- Out of scope: Sign in with Apple / Google (no accounts on the Simulator), Apple Health
  data, the Live Activity, a real gym check-in. If onboarding offers a way past sign-in or
  check-in in demo mode, take it; if it does not, report it as a blocker and stop.
- Budget: about 35 actions, then write the report.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. Onboarding to the main Card: every step reachable, Back goes to the previous step only.
2. Your persona's goal (personas.json, `goal`).
3. Sheets (the panels that slide up): every button inside one must be visible and tappable,
   including with the keyboard up. Dragging a sheet down closes it without doing anything.
4. Swipe back: from Profile it returns to the main Card; on the main Card it must NOT go
   anywhere (it must never return to onboarding or sign-in).
5. Logging: the Log Set screen, the weight ruler, repeating a set, deleting a set (swipe left
   on a set row), ending a session (a hold, not a tap), the summary that follows.
6. Share: the graphics carousel after a session; count the graphics you can see.
7. Layout on THIS device: cut or overlapping text, buttons under the home bar or keyboard,
   anything unreadable at your text size. Jerky or stuck animation is a finding.
8. Wording: no exclamation marks, no emoji, nothing that reads as a placeholder.
9. Accessibility: when `screen.py` ends with an `accessibility check` line, look at those
   controls. Report each kind once: minor, unless it stops a task.
10. Colour: report anything green.
11. Language: the app ships in English only, so English text on a phone set to another
    language is expected: report it once, as minor. Do report: dates or numbers that read
    wrong for your locale or mix formats, layouts broken or mirrored badly under your
    language (right to left for Arabic), and names in your script that are refused, cut,
    or shown as boxes or question marks.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first: screenshot number(s), steps, actual, expected, severity
     (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Log Set", "screens": ["05", "06"]}]}`
