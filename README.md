# Chalk Talk — Baseball Board

A personal iPad coaching whiteboard for teaching basic baseball to little
players. A simplified, personal-use take on tools like Baseball Instincts:
drag players around a field, chalk arrows with your finger, and play back
animated situations so little players can *see* where to go. It also fits a
phone, including a folding phone open or closed.

Everything is one self-contained web page — no accounts, no server, no App
Store. It runs entirely on the device and keeps working offline once installed.

## Features

- **Touch tactical board** — 10 fielders (four outfielders: Left Field, Left Center, Right Center, Right Field), a batter,
  two bench crews (three green Base Invaders with antennae and three red
  opposing runners), and a ball, all draggable with a finger. Drop the ball on a
  fielder and he holds it: drag him and the ball goes along. Tap a player to
  light him up and dim everybody else; tap him again, the grass, or UNDO to stop.
- **Names and jobs** — the NAMES button goes round: position names, then JOBS
  (one word under each fielder: GET IT, COVER 2ND, BACKUP, READY…), then off.
- **Chalk arrows in six colors** — white, violet, red, blue, green and black
  (yellow is reserved for the ball). Tap a colour and sketch arrows on the
  field; SOLID and DOTTED set the line. Every mark has a dark edge so it reads
  in the sun. CLEAR wipes the chalk.
- **UNDO** — takes back the last change, whatever it was: a moved player, a
  line, an out, a step, a lesson loaded by accident, even RESET. The last 40
  changes, until the app is closed.
- **Ball trails** — tap the ball to choose GROUND BALL (dotted), FLY BALL
  (arc), LINE DRIVE (straight) or THROW (thin at the hand, thick at the
  glove), then drag the ball to where it goes and the trail is drawn behind it.
  Trails are always tracker yellow with a dark edge — a yellow line on this
  board always means the ball. Drop the ball on a player and he holds it.
- **Outs box, signal band and base coaches** — tap a dot to set 0-3 outs; tap
  a colour in the green / yellow / red band to light it up. Whenever one of
  your runners (or the batter) is on the field, a coach's cap appears past
  first and third in the band's colour, so it doubles as the stoplight for a
  wristband running system.
- **Cones** — tap CONE + to drop a traffic cone for laying out drills, drag
  a cone to a bench to take it off, or CLEAR CONES to sweep them all. They save
  with the board and with named plays.
- **Situation builder** — at the top of the Situations tab: pick who bats, tap
  the bases that have runners, tap the player the ball is hit to, and set the
  outs. LOAD puts it on the board and asks "What do you do?" (tap the caption
  for the answer), ROLL makes one up, and SHOW THE ANSWER opens the lesson that
  matches, when there is one.
- **Situations** — one tap sets up the bases: runner on 1st, 1st & 2nd, bases
  loaded, 2nd, 2nd & 3rd, or 3rd, as an offense drill (your runners) or a
  defense drill (the other team), with a coaching tip for each. Runners wear
  the number of their base, so the runner on second is 2.
- **My lineup** — arrange the fielders the way your team actually plays, then
  save it at the bottom of the Situations tab; RESET and every Situation use it from then on.
- **Animated plays** — tap SAVE STEP to snapshot the field, move the players,
  and SAVE STEP again. Each step also keeps the chalk drawn at that moment, so
  arrows appear as the play reaches them; arrows from the step before turn
  faint. On your own plays a dotted path shows how each player got there.
  Runners follow the base path. PLAY runs the whole play from step 1
  (it reads STOP while running, and STOP always lands on a whole step); SLOW
  runs it at half speed.
- **Step strip** — a line-score row of numbered boxes: BACK, 1 2 3 …, +, SLOW,
  NEXT. It sits on the grass above the fence on the iPad and becomes the STEPS face of the
  bottom rail on a phone. NEXT walks one step, a number jumps to that step,
  and + saves the board as a new step. Tap the lit number for the step menu:
  FIX STEP (save your changes over that step), ADD STEP AFTER, ADD WORDS,
  DELETE STEP and CLEAR ALL STEPS.
- **Step captions** — give a step a few words and they show in a floating tip
  when you land on it: "STEP 2 OF 4  First base first!"
- **Nothing lost by accident** — UNDO brings it back, and RESET, DELETE STEP, CLEAR ALL STEPS and
  deleting a saved play need a second, deliberate tap on SURE? (a quick double
  tap, or a kid mashing the button, does not count). Changed a step and tapped
  BACK, NEXT, a number or PLAY? The first tap asks SURE? and says how to keep
  the change. Loading over unsaved steps asks first: SAVE IT or REPLACE.
- **Guess first** — a lesson whose first step asks a question opens on it (tap the
  caption for the SAY THIS line). Let a player drag somebody to where he thinks
  the play goes, then tap NEXT: everybody slides to the real answer.
- **25 built-in lessons** — 6 T-ball basics (where to stand, run through
  first, run the bases in order, ground ball to first, step on second for the
  out, throw it in from the outfield) and 19 playbook lessons in five groups:
  running the bases; ball, base or backup; forces and tags; fly balls;
  outfield and cutoffs. Each card is marked NOW or COACH PITCH, opens with a
  SAY THIS line for the huddle, and expands to show the steps and every
  player's job. A white ring marks the player each step is about.
- **My Plays** — save any board setup (including its steps, words, outs and
  stoplight) by name and pull it up at practice. SAVE OVER, rename, copy, or
  send a play to another device as a file or a code you can paste; BACK UP ALL
  keeps a copy of every play. Stored on the device via localStorage.

## Get it on your iPad

1. **Host the files** (one-time, free): in this GitHub repo go to
   **Settings → Pages**, choose **Deploy from a branch**, pick this branch and
   the `/ (root)` folder, and save. GitHub gives you a URL like
   `https://<username>.github.io/Baseball/`.
2. On the iPad, open that URL in **Safari**.
3. Tap the **Share** button → **Add to Home Screen**.

You now have a Chalk Talk icon on the home screen. It opens fullscreen like a
native app, and the service worker caches everything, so it works at fields
with no signal.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app — markup, styles, logic and lessons in one file |
| `manifest.json` | Web-app manifest (name, icons, fullscreen display) |
| `sw.js` | Service worker: cache-first offline support |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | Home-screen icons |

No build step and no dependencies — edit `index.html` and reload. The six
T-ball basics live in `TBALL_LESSONS` in `index.html`. The 19 playbook lessons
also live in `index.html`, between the `/*PLAYBOOK:BEGIN*/` and
`/*PLAYBOOK:END*/` markers, but they are generated: `research/build_lessons.py`
writes them from `research/scenarios-v18.json`. The `research/` folder is
git-ignored and stays on the coach's Mac, so the copy in `index.html` is the
one that ships. To change a playbook lesson, edit the JSON and run
`python3 research/build_lessons.py` from the project folder; anything typed
between the markers by hand is overwritten on the next run.
