# Gameplay — Mayın Tarlası (Minesweeper)

## Rules

- Mines are hidden in the grid. An opened cell shows how many of its 8 neighbours are mines; a 0 opens its neighbours automatically.
- You win when every cell without a mine is open. The remaining mines are then shown flagged.
- **Safe first tap:** in a normal game the mines are placed after the first tap; the tapped cell and its 8 neighbours stay free, so the first tap always opens an area.
- **No guessing:** a mine layout is only used if the whole board can be opened from the first cell using certain deductions (single cells, subsets and the total mine count). There are never 50/50 situations.

## Levels

All levels have nearly the same aspect ratio, so the board frame keeps its size and the cells are fitted inside it.

| Level | Grid (columns × rows) | Mines | Density |
|---|---|---|---|
| Easy | 11 × 12 | 17 | 13% |
| Medium | 12 × 13 | 28 | 18% |
| Hard | 13 × 15 | 41 | 21% |
| Expert | 14 × 16 | 51 | 23% |

**Daily board:** the start cell is the centre of the board and is shown as a glowing cell; the first tap always opens it. Size by weekday:

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
| 11×12 / 16 | 11×12 / 18 | 12×13 / 26 | 12×13 / 29 | 13×15 / 38 | 13×15 / 43 | 14×16 / 51 |

**Shared:** a board opened from a code. **Archive:** the daily board of a past day.

## Screen

Title · menu · level indicator · **+** menu, then the info boxes **Mines** (mines minus flags), **Time** (starts with the first opening; tap to pause) and **Best**, a progress bar of opened safe cells, the board and a single **Flag** button. There is no undo, auto flag or hint.

## Input

| Action | Touch | Mouse | Keyboard |
|---|---|---|---|
| Open | Tap (normal mode) · long press (flag mode) | Left click | Space / Enter |
| Flag / unflag | Tap (flag mode) · long press, 380 ms (normal mode) | Right click | F |
| Chord | Tap or long press an opened number | Left or middle click on a number | — |
| Flag mode on/off | Flag button | Flag button | B |
| Move / pause | — / time box | | Arrow keys / P |

- **Flags are limited** to the number of mines. When the Mines counter is 0, no new flag can be placed; the cell and the counter shake.
- **Question marks** (setting): a flagged cell becomes "?" when flagged again (flag → ? → empty). A question mark does not use up a flag.
- **Chord:** when a number has as many flags around it as its value, its other closed neighbours are opened; otherwise the neighbours shake. A wrong flag can make a chord hit a mine. Chording can be turned off.
- A touch that moves more than 12 px is cancelled.

## Hitting a mine

The game ends at once: the mine that went off turns red, the other mines are revealed one after another by distance and wrong flags are crossed out. The only option is **New game**. Losing resets the win streak.

## Stars

The target time is the number of mines × 6 seconds (Easy 1:42, Medium 2:48, Hard 4:06, Expert 5:06).

```
★★★  time ≤ target
★★   time ≤ 2 × target
★    slower
```

## Sharing and replay

- **Board code:** `MT:<columns>x<rows>:<start>:<mine indices>`, numbers in base 36, mines separated by commas. In a normal game the code exists after the first tap.
- **Share result:** title, time, stars, mine count and a 5×4 summary of the board: 🟩 clear area, 🚩 area with mines, 💥 the area where a mine went off.
- **Watch replay:** every move (open, chord, flag) is played again.

## Daily puzzle, streak and calendar

- The daily board is generated from the date (YYYYMMDD) as a random seed, so everyone gets the same board on the same day, on every platform.
- Solving the daily board on consecutive days builds a streak; the best streak is kept. Archive games do not affect the streak.
- The calendar in Statistics starts on Monday. Solved days are filled, today is outlined. Tapping today opens the daily board; tapping a past day opens it from the archive (up to 12 months back).

## Saving

Every level keeps its own game in progress, so switching levels never loses progress. The game is saved after every move and every 5 seconds while the clock runs.

## Badges (50)

Badges are checked when a game is won. Once earned, a badge is kept together with the date. Badges with a counter (total games, games on a level, streak, clean games, total stars, all levels) show their progress on the badge card and in the badge details; the side panel on wide screens shows the closest badge.

| # | Category | Badge | How to earn it |
|---|---|---|---|
| 1 | Getting started | First sweep | Earned when you clear your first board. |
| 2 | Getting started | Warm-up | Earned when you clear 3 boards in total. |
| 3 | Getting started | Midfield | Earned when you clear a board on the Medium level. |
| 4 | Getting started | Bold step | Earned when you clear a board on the Hard level. |
| 5 | Getting started | Expert | Earned when you clear a board on the Expert level. |
| 6 | Getting started | Good morning | Earned when you clear your first daily board. |
| 7 | Getting started | Friend's board | Earned when you clear a board a friend shared with you as a code. |
| 8 | Getting started | All-rounder | Earned when you clear at least one Easy, Medium, Hard, Expert and Daily board. |
| 9 | Speed | Quick hands | Earned when you clear a board on the Easy level in under 3 minutes. |
| 10 | Speed | Lightning | Earned when you clear a board on the Easy level in under 2 minutes. |
| 11 | Speed | Brisk pace | Earned when you clear a board on the Medium level in under 5 minutes. |
| 12 | Speed | Whirlwind | Earned when you clear a board on the Medium level in under 4 minutes. |
| 13 | Speed | Cool head | Earned when you clear a board on the Hard level in under 9 minutes. |
| 14 | Speed | Storm | Earned when you clear a board on the Hard level in under 7 minutes. |
| 15 | Speed | Expert pace | Earned when you clear a board on the Expert level in under 14 minutes. |
| 16 | Speed | Light speed | Earned when you clear a board on the Expert level in under 10 minutes. |
| 17 | Speed | Morning run | Earned when you clear the daily board in under 8 minutes. |
| 18 | Speed | Sunrise | Earned when you clear the daily board in under 5 minutes. |
| 19 | Mastery | Flawless | Earned when you clear a board under the target time for 3 stars. |
| 20 | Mastery | Master | Earned when you clear a board on the Hard level with 3 stars. |
| 21 | Mastery | Legend | Earned when you clear a board on the Expert level with 3 stars. |
| 22 | Mastery | No flags | Earned when you clear a Medium or harder board without placing a single flag. |
| 23 | Mastery | Pure logic | Earned when you clear a board on the Expert level without placing a single flag. |
| 24 | Mastery | Sharp eye | Earned when you flag every mine correctly and clear the board. |
| 25 | Mastery | One click | Earned when you open more than half of the safe cells with your first tap and then clear the board. |
| 26 | Mastery | Chord master | Earned when you chord 20 times on a single board and clear it. |
| 27 | Mastery | Chord virtuoso | Earned when you chord 50 times on a single board and clear it. |
| 28 | Mastery | Flagless master | Earned when you clear a board on the Hard level without placing a single flag. |
| 29 | Streaks | Three days | Earned when you clear the daily board 3 days in a row. |
| 30 | Streaks | Weekly streak | Earned when you clear the daily board 7 days in a row. |
| 31 | Streaks | Two weeks | Earned when you clear the daily board 14 days in a row. |
| 32 | Streaks | Monthly streak | Earned when you clear the daily board 30 days in a row. |
| 33 | Streaks | Hundred days | Earned when you clear the daily board 100 days in a row. |
| 34 | Streaks | Winning run | Earned when you clear 5 boards in a row without losing. |
| 35 | Streaks | Unstoppable | Earned when you clear 10 boards in a row without losing. |
| 36 | Milestones | Devoted | Earned when you clear 10 boards in total. |
| 37 | Milestones | Regular | Earned when you clear 25 boards in total. |
| 38 | Milestones | Mine hunter | Earned when you clear 50 boards in total. |
| 39 | Milestones | Centurion | Earned when you clear 100 boards in total. |
| 40 | Milestones | Legendary player | Earned when you clear 250 boards in total. |
| 41 | Milestones | Star hunter | Earned when you collect 50 stars in total. |
| 42 | Milestones | Constellation | Earned when you collect 150 stars in total. |
| 43 | Milestones | Hard lover | Earned when you clear 10 boards on the Hard level. |
| 44 | Milestones | Expert hunter | Earned when you clear 5 boards on the Expert level. |
| 45 | Milestones | Daily habit | Earned when you clear 10 daily boards in total. |
| 46 | Time | Night owl | Earned when you clear a board between 0:00 and 5:00. |
| 47 | Time | Early bird | Earned when you clear a board between 5:00 and 8:00. |
| 48 | Time | Lunch break | Earned when you clear a board between 12:00 and 14:00. |
| 49 | Time | Weekend | Earned when you clear a board on a Saturday or Sunday. |
| 50 | Time | Marathon | Earned when you spend more than 15 minutes on a single board and still clear it. |

## Settings

| Setting | Default |
|---|---|
| Chording | On |
| Question marks | Off |
| Sound · Vibration · Show timer | On |

Language, accent colour (blue, green, purple, orange, latte) and theme (system, light, dark) are under Appearance. In the desktop app the Window section adds Full screen, Always on top, the window size and Media controls.
