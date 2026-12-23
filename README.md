# NoPop Bubble Reef (Android)

A family-friendly bubble shooter for Android: aim the pearl cannon, match
three or more bubbles of a colour, drop whole clusters into the lagoon, and
rescue the star bubbles hiding in the reef. **30 levels across 5 reef zones.**
Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Bubble Reef is part of the NoPop family; every NoPop title keeps this promise.

## Features

- **30 levels in 5 reef zones** (6 levels each): Shallow Lagoon, Coral
  Gardens, Kelp Forest, Turtle Cove and Midnight Trench. Bubble colours rise
  from 3 to 6 and the reef grows from 4 to 8 rows as you progress. Every
  third level is a **star rescue** — free every star bubble; the others ask
  you to clear the whole reef. Finish a level to unlock the next; locked
  levels are greyed out with a lock. Each level earns up to ★★★ based on how
  few shots you use, and progress, stars and best scores are saved on-device.
  Any unlocked level can be replayed at any time — there are no lives or
  energy timers, so losing just means "try again".

  | Levels | Reef zone | Bubble colours | Rows |
  |---|---|---|---|
  | 1–6 | Shallow Lagoon | 3–4 | 4–5 |
  | 7–12 | Coral Gardens | 4–5 | 5–6 |
  | 13–18 | Kelp Forest | 5 | 6–7 |
  | 19–24 | Turtle Cove | 5–6 | 7–8 |
  | 25–30 | Midnight Trench | 6 | 8 |

- **Proper bubble physics**: hex-offset grid, drag to aim with a dotted
  trajectory preview that includes a bounce off the reef wall, release to
  shoot. Matching 3+ pops; bubbles left hanging drop for bonus points.
- **Fair shooter**: the cannon only ever loads colours that are still on the
  board, and a next-bubble preview lets you tap to swap before shooting.
- **Look & feel**: glossy bubbles over a sunlit reef with rising background
  bubbles and coral, a menu and level select with stars and
  locks, and a small dimmed corner HUD (level, goal, score, shots) — no
  popups in the middle of the screen during play. The pause screen only
  appears when you tap pause; win/lose screens appear only after the level
  ends.
- **Touch-first**: drag-aim, release to fire, drag down to cancel; haptic feedback and sounds with a mute toggle.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

## Install

Copy `BubbleReef-v1.0.apk` to the phone and open it. Android may ask you to allow installs from your file manager/browser once.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, or pick any
   unlocked level from **Levels**.
2. Drag to aim — the dotted line shows the path, including one bounce off the
   reef wall — and release to shoot. Drag down below the cannon to cancel.
3. Match 3 or more bubbles of the same colour to pop them. Bubbles left
   hanging with nothing to hold them drop for bonus points.
4. Clear the reef (or rescue every star bubble on star levels) before your
   shots run out, and do not let bubbles cross the dashed line.
5. Tap the small next bubble beside the cannon to swap it with the loaded
   one.
