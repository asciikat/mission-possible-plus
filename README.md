# Mission Possible Plus

Mission Possible, plus **The Hood**. Everything from the Mission Board to-do list
and its **Ezycal** calendar tab, with a new **Hood** tab: the GTA-style map of
your homies from [asciikat/homies](https://github.com/asciikat/homies).

Single page: `index.html`. The Ezycal tab shows the separate calendar at
`../calendar/`, and the Hood tab shows The Hood at `../homies/` (both in a frame,
loaded the first time you open the tab).

Tabs: **Today**, **Tomorrow**, **Jail**, **Sahara**, **Ezycal** (the calendar), **Hood** and **Notes**.

## The Sahara tab

One list for everything Sahara, with no timer. Things here never age, go to Jail, move to
Today or pay cash. Tap the circle to tick something off, tap the text to edit or delete it,
and **Clear done** sweeps out the ticked ones (with Undo). It syncs and backs up like notes.

It is the same list as the Sahara tab in Mission Possible Pro (`mp_sahara`). Things added
here show up in Pro's To-do section, and things from Pro's other sections show up here
and keep their section.

## Add to day planner

Tap a job on **Today**, **Tomorrow** or **Jail**, or an item in **Sahara**, then **Add to day
planner**. It goes into Ezycal for 30 minutes at the next free time today, and the to-do shows when
(like **10:15am**). A Tomorrow job goes on the day it lands.

**Done in one is done in the other:**

- Tick it in Ezycal and the job is finished here, with its pay, win and heist slot. A Sahara item is
  ticked off. If Plus was closed, it catches up when you open it.
- Finish it here and it's crossed out in Ezycal.
- Un-tick it in Ezycal and it comes back here, and the pay comes back off.

**Take out of planner** (same place) removes it from the day. So does dropping the job, deleting the
Sahara item or pushing it to tomorrow. Undo puts it back. To change the time, move it in Ezycal.

It loads Ezycal's own `../calendar/link.js`, so if the calendar isn't there the button just isn't
shown. It works the same in Mission Possible Pro, and a to-do planned in one shows in the other.

## The Hood tab

The Hood lives in its own repo and site (`asciikat.github.io/homies/`). This tab
shows the live version, so any update to The Hood shows up here automatically.
Because both are on `asciikat.github.io`, your homies, missions and stash are the
same ones as in the standalone Hood on that device.

## Full screen

The Ezycal and Hood tabs each have a **⛶ Full screen** button, like raccoon
mode. The tab covers the whole screen, and where the browser allows it, hides
the browser bars too. **Shrink**, Esc, or the phone's back gesture puts it back.

## Mission Possible Plus vs Mission Possible

Both apps live on `asciikat.github.io`, so on the same device they share the
same board (jobs, cash, notes) and, once you sign in, the same synced board.
Plus is Mission Possible with the extra tab. They install as two separate apps,
and Plus keeps its offline copy under its own name (`mpplus-*`) so the two never
clear each other's. The
**gear** at the top right opens Settings: switch any tab on or off (hiding a tab
never deletes what's in it), and look up the **pay rates & rules** and the **rank
ladder**. On a phone the tabs wrap onto a second row so none hide off the edge.
**Gangsta Credit** (5 wins = a heist) is the small panel under the job board. The
**raccoon icon** next to it opens raccoon mode (see below). **The Big
Score** is the slim gold bar under the banner; tap it to plan it, add prep steps or
cash it in.

Notes and jobs trade places: each note has **Today** and **Tomorrow** buttons that turn it
into a job (jobs are one line, 140 letters max), and a job's menu (tap its text) has
**Move to notes**. Every move has Undo.

Notes sync between devices and are included in Save/Merge backup (newest edit wins; a
deleted note stays deleted). Tab choices and the running timer stay on each device.

## Raccoon mode

The raccoon icon opens the timers, laid out like the board. The first time, it asks you
to name your raccoon (**Rackem** unless you pick something else); **Rename** changes it
any time. Three tabs:

- **5 min**: one tap starts a 5-minute quick raid and goes full screen. The
  **+1 min** box adds a minute at a time, but the raccoon gets wilder with every
  minute, and every 5 extra minutes a message pops up: it's into your stash, then the
  stash is gone, then it's raiding your fridge, and so on. The messages are the
  `COON_CHAOS` list in `index.html` (`{name}` is the raccoon's name); edit them freely.
  The raccoon's face changes with the trouble too: calm at first, sneaky once it's into
  your stash (+5 and +10), feral from the fridge on (+15). The three faces are
  `icons/raccoon/calm.webp`, `sneaky.webp` and `feral.webp` (square, transparent, 512px);
  swap in new art with the same names.
- **You choose**: any length from 1 minute to 4 hours, with −5 / +5 buttons.
- **Plan**: line up 5-minute raids like jobs (or pull them in with **From Today**).
  Six raids make half an hour, then a 5-minute break; up to 12 raids, an hour. Tap a
  raid to move it earlier, later or remove it. **Start the run** plays them in order:
  the raid you're on shows as a job card, and tapping its circle moves on early.

Timers fill the whole app while they run (Shrink tucks one into a corner chip; tap it
or the icon to bring it back). The raccoon's name, your plan and a running timer stay on
each device.


## Host free on GitHub Pages
1. Merge to `main`.
2. Repo **Settings → Pages → Deploy from a branch → `main` / root → Save**.
3. Open `https://asciikat.github.io/mission-possible-plus/`.

Without sync, your jobs and cash are saved only in each browser. **Save backup**
/ **Merge backup** at the bottom of the page combine two devices by hand: jobs
from both are kept, jobs finished or dropped on either device stay gone, and
cash, wins and heists keep the higher number.

## Install as an app
Open the site and tap **Install app** (bottom of the page, or the pink ⤓ icon at
the top when your browser offers it). Android Chrome and desktop Chrome/Edge
install it directly; on iPhone the button shows the Safari *Share → Add to Home
Screen* steps. Once installed it opens full-screen with its own icon and works
offline; sync catches up when you're back online.

## Turn on sync (phone ↔ desktop, free)
Sync uses Firebase's free plan: you sign in with Google on each device and
changes show up on the other one within a few seconds. About 10 minutes, once.

1. Go to <https://console.firebase.google.com>, click **Create a project**,
   name it (e.g. `mission-board`). Google Analytics can be switched off.
   The free "Spark" plan is all you need; no card required.
2. **Build → Authentication → Get started → Sign-in method → Google → Enable**,
   pick your email as support email, **Save**.
3. Still in Authentication: **Settings → Authorized domains → Add domain** →
   `asciikat.github.io` (your GitHub Pages address, without `/todo`).
4. **Build → Firestore Database → Create database**. Pick a location near you,
   choose **production mode**, **Create**.
5. In Firestore open the **Rules** tab, replace everything with this, then **Publish**:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /boards/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
       match /homies/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
       match /calendar/{uid} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
   This makes each board, Hood and calendar readable and writable only by the Google account that owns it.
   The same rules are in `firestore.rules`. The `homies` and `calendar` lines are what turn on sync for
   The Hood and Ezycal.
6. Click the **gear → Project settings → Your apps → Web (`</>`)**, register an
   app called `Mission Board` (no Firebase Hosting needed), and copy the
   `firebaseConfig = { ... }` values it shows.
7. On GitHub open `firebase-config.js` → **Edit** (pencil) → replace `null`
   with those values (see the example in the file) → **Commit changes** to `main`.
8. After a minute, reload the site on each device, scroll to the bottom and tap
   **Sign in to sync**. Sign in with the same Google account everywhere.

The values in `firebase-config.js` are meant to be public; the rules in step 5
are what keep your board private. Your to-dos are stored in your Firebase
project.

How sync combines changes: new jobs from either device are added; finished,
dropped or moved jobs disappear everywhere; the newest star change wins; cash,
wins and heists keep the higher number. Undoable actions (drop, reset stars,
call off a big score) wait about 6 seconds before syncing so Undo still works.

### Hood and Ezycal sync too
The Hood (`homies/{uid}`) and Ezycal (`calendar/{uid}`) sync through the same Firebase project and the same
Google sign-in. Sign in once with **Sign in to sync** on the board and both tabs pick it up; each also has
its own sign-in when opened on its own. Nothing to configure beyond the two rules above.
To-dos in the day planner sync both ways through the board, even when Ezycal isn't open.

Optional: drop your own jingle next to `index.html` as
`Mission_passed_jingl_#2-1783759697834.mp3`; otherwise a built-in fanfare plays.
