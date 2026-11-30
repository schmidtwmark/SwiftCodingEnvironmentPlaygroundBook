# Handoff: SwiftCodingEnvironmentPlaygroundBook

Written 2026-11-29 for moving this project from Claude Code on the MacBook Air to Orca on the Mac Mini.
It summarizes the agent sessions behind this repo's fall 2026 work, so a new agent can pick up
without the old transcripts. Read this first, then `claude.md` (project overview) and
`GameModules/Tests/README.md` (Game Design engine and tests).

## What this repo is

The source for the Swift Playgrounds books Mark uses in his 4-week freshman intro CS course
(about 17 class days, 40-minute periods, about 22 students, school iPads with hardware keyboards).
Students get the books only as `.playgroundbook.zip` downloads linked from the course website.
Apple removed subscription feeds, so don't suggest that route.

The books (one Xcode scheme each; one chapter or set of chapters per book via xcconfig/build settings):

| Book | Scheme | Chapters | Auto-imported module |
|---|---|---|---|
| Text Console | `TextPlaygroundBook` | Chapter1 "Console" | `TextAPI` |
| Turtle (+ Turtle Answer Key) | `TurtlePlaygroundBook` | Chapter2 "Turtle" | `TurtleAPI` |
| Robot (+ Robot Answer Key) | `RobotPlaygroundBook` | Chapter3 Robot Basics, 4 While Loops, 5 Counting Loops, 6 For Loops, 7 If and Functions | `RobotAPI` |
| Bug Hunt (+ answer key) | built by `RobotPlaygroundBook` | Chapter8 (32 pages, mixed robot and text) | `RobotAPI` + `TextAPI` |
| Game Design (+ answer key) | built by `RobotPlaygroundBook` | Chapter9, 11–16 (Parts 1–7; there is no Chapter10) | `GameAPI` only |

`inject_solutions.sh` (a build phase) strips the `// MARK: - Solution` blocks from student books,
makes the answer keys, and builds the Bug Hunt and Game Design books (step 4 also typechecks
GameAPI and every Game Design page for iPad). Its header comment explains every step.

**`claude.md` is out of date:** it still describes only two templates and a `BookAPI` module. The
modules are now `TextAPI`, `TurtleAPI`, `RobotAPI` (in `PlaygroundBook/Modules`) and `GameAPI`
(in `GameModules/`, outside the Xcode project on purpose so the other books never ship it).
Updating `claude.md` would be a good first task.

## History (fall 2026)

- **Sept 2026: course review and bug fixes.** A report diagnosed why the middle of the course
  (days 6–13) turned into code copying, and recommended self-checking skill pages, bringing the
  robot back for loops and sensors, and a turtle ladder. Fixed in source: robot hang after a
  win/loss, every win saying "Perfect!" (par values now set: 6, 10, 22, 9, 13, 20, 20, 48), console
  TextField autocapitalizing, robot scheme carrying the turtle ContentIdentifier, turtle README
  saying rotate is clockwise (it's counter-clockwise), Level 8's hidden solution losing.
  Mark rejected merging the books into one (keep separate books) and the subscription feed.
- **Robot book grew:** bigger loop levels, a Learn page, Chapters 4–7, the Robot Answer Key.
- **Turtle book:** Square, Star and Snowman tutorial pages; `rotateLeft/Right`, `arcLeft/Right`,
  `ovalLeft/Right`, background color, `goTo`, `setHeading`, an arc drift fix, nicer default color,
  the Turtle Answer Key.
- **Bug Hunt:** a separate book built from Chapter8, with an answer key.
- **Game Design (Oct 8–12):** a Unity-style emoji platformer book that replaced the planned
  Wordle/Guess-My-Number unit for Days 13–14. It went through versions v1–v8, was tested on an
  iPad (60 fps, arrow keys work), and was taught. Committed in `a09887b` and `e4b1c60`.
  The website kept the old arrays/Wordle lesson as a backup plan.

All of that work is committed and pushed; `main` matches `origin/main`.

## Game Design book: decisions to keep

These came from Mark's feedback; keep them unless he says otherwise.

- Students write **functions** (never call them "scripts"): `startPlayer(player:)`,
  `updatePlayer(player:)`, `startCrab(crab:)`/`updateCrab(crab:)` (also Bee, Ghost, Frog),
  `playerTouchedCoin(coin:)`, `playerTouchedEnemy(enemy:)`, `playerTouchedFlag()`,
  `startGame/updateGame(game:)`. The engine calls them 60 times a second.
- **Consistent rules:** everything moves only through `speedX`/`speedY`. No `me` parameter, no
  `forward()`. Each function takes its thing as a typed parameter.
- **No `deltaTime`** (too confusing). Timers are Int frame counts.
- **One chain, nothing hidden:** each page's starter is the previous page's full solution plus a
  stub, so the next page shows the answer. All built-in behavior (winning, getting hurt) is visible
  student code. The source of truth is `GameModules/Tools/chain.py` (`check` / `sync`).
- **No giveaways in prose:** page cards are short; progressive hints live on separate prose-only
  "Hints: <Part>" pages at the end of each Part.
- **The goal header sits above the game** (UIKit `GoalHeaderView`): title, ✅/❌ checklist, short
  status, inspector. No hint or feedback text there.
- No Monday/Tuesday split: students work at their own pace through feature Parts.
- Jump Buffer and Short Hop were cut (too hard); Coyote Time is in Part 1.
- Sound is quiet by default: `game.soundVolume` 0–100, default 30.
- The HUD (score, deaths, lives) isn't free; each is its own page.
- Posters are 1024×1024 title cards with content in the central 50%, because Playgrounds
  aspect-fill crops them.

## Gotchas learned the hard way

- **Swift Playgrounds on iPad compiles against a different SDK than Xcode.** An Xcode
  `swiftc -typecheck` passing doesn't prove the iPad will build it. `UnsafeMutableAudioBufferListPointer`
  broke the iPad build. The fix reads `bufferList.pointee.mBuffers` directly, and
  `inject_solutions.sh` now greps GameAPI for such overlay-only symbols. Prefer plain APIs in book
  modules, and get an on-device test before shipping engine changes.
- Game Design uses an in-process live view (hidden code calls `startPage(...)`, page
  `PlaygroundLoggingMode` Off, no `LiveView.swift`), unlike the other books' remote live view.
- Top-level student vars on Game Design pages rely on `SwiftVersion` 5.7 in the page manifests.
- `GameViewController.begin` calls `loadViewIfNeeded()` first; without it the ▼ button and key
  hint can go missing.
- `/tmp` (agent scratchpads) gets wiped on restart. Keep deliverables in a persistent folder.

## How to build and test

```bash
GameModules/Tests/run-tests.sh          # Game Design: chain check, engine rules, fuzz, iOS typechecks, prose
xcodebuild -project PlaygroundBook.xcodeproj -scheme RobotPlaygroundBook build   # Robot + Bug Hunt + Game Design (+ keys)
xcodebuild -project PlaygroundBook.xcodeproj -scheme TurtlePlaygroundBook build
xcodebuild -project PlaygroundBook.xcodeproj -scheme TextPlaygroundBook build
```

`GameModules/Tests/README.md` covers the test suite and how to change a page.
`LiveViewTestApp` runs live views on the simulator.
Shipped zips go to the website repo under `playgroundbooks/` (e.g. `playgroundbooks/gamedesign/`).
**Answer keys are never published on the website.**

## Open items and ideas

- **Deferred bug:** `LiveViewController.liveViewMessageConnectionClosed` always finishes with
  `.success`, so a crashed run shows the green "Success" banner. The fix was deferred because it
  changes how every run ends and needs an on-device test.
- Update `claude.md` to match the current modules and books.
- **Browser replacement research (Oct 15):** Mark is exploring moving off Swift Playgrounds to a
  browser app where student code runs client-side, with no IT involvement and no accounts.
  He chose TypeScript. A prototype, **CodeBook**, lives in a separate repo (see below) with the
  Text Console book ported. Next books to port: Robot, Turtle, Game Design, Bug Hunt. Railway
  hosting is on hold until Mark says go.

## Related repos and folders (not in this repo)

| What | Where (on the MacBook Air) | Moving it |
|---|---|---|
| Course website + Marp slide decks (`qnd/`) | `/Users/Shared/website` | GitHub `schmidtwmark/website`, pushed. Clone it. |
| CodeBook browser prototype (TypeScript, Vite, CodeMirror) | `/Users/Shared/codebook` | GitHub `schmidtwmark/codebook` (private), pushed. Clone it, then `npm install`. Its `DESIGN.md` holds the architecture; `npm test`, `npx tsc -p tsconfig.json --noEmit` and `npm run build` check it. |
| Game Design deliverables, snapshots, screenshots | `~/Documents/GameDesignBook-out` (46 MB) | Not in git. Copy by hand if wanted. |
| Final-project tracking data and Turtle code checker | `/Users/Shared/qnd-final-projects` | **Contains student data.** Never commit or publish. Copy by hand only if needed. |

Agent memory files from the old sessions (in `~/.claude/projects/` on the Air) don't move with
the repo; this document replaces them.

## Working agreements with Mark

- Commit or push only when he asks; each approval covers one action.
- Never `git checkout`, `stash`, `reset` or `clean` in this repo without asking. Leave his own
  uncommitted edits alone.
- Keep student names and data off anything public, including this repo (it's public on GitHub).
- He prefers separate books over one multi-chapter book.
- Keep student-facing prose concise; put elaborate help on Hints pages.
