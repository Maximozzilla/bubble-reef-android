# NoPop Bubble Reef (Android)

A family-friendly bubble shooter for Android: aim the pearl cannon, match
three or more bubbles of a colour, drop whole clusters into the lagoon, and
rescue the star bubbles hiding in the reef. **30 levels across 5 reef zones.**
Built as a tiny native Java WebView wrapper around a single self-contained
HTML5 game (`app/src/main/assets/index.html`) — no dependencies, no downloads,
works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives, no energy timers, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Bubble Reef is part of the NoPop family; every NoPop title keeps this promise.

Version 1.0 · minSdk 24 · targetSdk 34 · package `com.minhas.bubblereef`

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
  bubbles and coral, a Play-Store-style menu and level select with stars and
  locks, and a small dimmed corner HUD (level, goal, score, shots) — no
  popups in the middle of the screen during play. The pause screen only
  appears when you tap pause; win/lose screens appear only after the level
  ends.
- **Touch-first**: drag-aim, release to fire, drag down to cancel; no zoom /
  scroll / pull-to-refresh, haptic feedback, synthesized Web Audio sounds
  with a mute toggle (no audio files).

## Project layout

```
bubble-reef-android/
├── README.md
├── .gitignore
├── build-apk.sh                  # command-line build (no Gradle needed)
└── app/src/main/
    ├── AndroidManifest.xml       # package com.minhas.bubblereef, v1.0 (code 1)
    ├── assets/index.html         # the whole game (HTML/CSS/JS, no dependencies)
    ├── java/com/minhas/bubblereef/MainActivity.java   # WebView wrapper
    └── res/mipmap-*/ic_launcher.png
```

## Build the APK

No Gradle/Android Studio required — just a JDK 17 and Android SDK
build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk   # contains build-tools/34.0.0 and platforms/android-34
./build-apk.sh
# -> build/BubbleReef-v1.0.apk
```

The script compiles resources with `aapt2`, compiles the Java source with
`javac`, dexes with `d8`, packages with `aapt2 link`, zipaligns, and signs.
By default it creates/uses a **local debug keystore** (`debug.keystore`,
git-ignored — never commit it) so the APK can be sideloaded. For a release
build, point `KEYSTORE`, `KEY_ALIAS`, `KEYSTORE_PASS` and `KEY_PASS` at your
own release keystore:

```bash
KEYSTORE=~/release.keystore KEY_ALIAS=myalias \
KEYSTORE_PASS=... KEY_PASS=... ./build-apk.sh
```

Alternatively, open the folder in Android Studio and import `app/` as a
module, or just open `app/src/main/assets/index.html` in any browser to
play/test the game without building.

## Install

Copy `BubbleReef-v1.0.apk` to the phone and open it. Because it is
debug-signed (sideload build), Android will ask you to allow installs from
your file manager/browser once. It installs alongside the other NoPop games
(each has its own package name).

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

## Notes

- All names, art, themes and level layouts in Bubble Reef are original; only
  the generic bubble-shooter mechanic is shared with the wider genre.
- Levels are generated deterministically in `genLevel()` in `index.html`
  (seeded patterns per zone); the pure game logic (hex neighbours, match
  flood fill, floating-cluster detection, snap placement, win/lose, stars)
  sits between the `PURE-START` / `PURE-END` markers and is unit-testable in
  Node.
- APKs are intentionally **not** committed to the repo (see `.gitignore`);
  attach built APKs to GitHub Releases instead.
