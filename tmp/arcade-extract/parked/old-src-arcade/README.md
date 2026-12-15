# CYP Arcade shared learning system

Every CYP Arcade game uses the same question bank, coins, age group, and missed-question tracking. Games never touch `localStorage` themselves. They talk only to `window.CYPArcade`.

| File | What it is |
| --- | --- |
| `arcade-core.js` | Shared save, coins, age groups, question picker, and the ready-made question card |
| `questions.js` | The question bank (267 questions, 9 topics, 3 age groups) |
| `haven-fort/` | Haven Fort, the base-building game, built on the shared system from the start |
| `worry-storm/`, `brave-quest/`, `hold-steady/`, `mission-ready/` | Games on the shared system. Hold Steady and Mission READY here are **copies**; the live versions are untouched until launch day. |
| `preview.html` | Browse and filter the bank, try the question card, and see the saved progress. Use it for content review. |

Not live yet: `.eleventy.js` has no passthrough for `src/arcade`. When the first game is ready, add this line next to the other passthroughs:

```js
eleventyConfig.addPassthroughCopy({ "src/arcade": "arcade" });
```

## Adding it to a game

```html
<script src="/arcade/arcade-core.js"></script>
<script src="/arcade/questions.js"></script>
```

List both files in the game's `sw.js` cache so they work offline.

```js
const A = window.CYPArcade;
const GAME = 'havenFort';

// Age group: 'little' (5–7), 'middle' (8–11), 'teen' (12+). null = not picked yet.
if (!A.age()) showAgePicker(k => A.setAge(k));
const ageInfo = A.ageInfo();          // { label, choices: 3 or 4, readAloud }

// This game's own data lives at games.havenFort. Other games' data is never touched.
let my = A.loadGame(GAME, { level: 1, gold: 0 });
A.saveGame(GAME, my);

// Shared coins
A.coins();                            // balance
A.addCoins(25, GAME);                 // e.g. finished a level (A.COINS.finish)
A.spendCoins(50);                     // true/false
A.buy('flag-gold', 100);              // cosmetic unlocks, shared across games

// Easiest way to ask a question: the built-in card (pause your game first)
pauseGame();
A.ask({ game: GAME, title: 'Wisdom Tower' }).then(result => {
  // result = { correct, coins, teach, correctAnswer, streak, q }
  if (result.correct) giveBoost();
  resumeGame();
});

// Or draw your own question UI
const q = A.next({ topics: ['res', 'fee'] });   // weighted, no repeats this session
const answers = A.choices(q);                  // shuffled, 3 or 4 by age
const r = A.answer(q, pickedText, { game: GAME });  // saves misses, stats, coins
showTeachLine(r.teach);
A.speak(q.prompt);                             // read-aloud (speechSynthesis)
```

`A.ask()` options: `game`, `title`, `topics`, `age`, `coins` (default 10), `consolation` (default 0), `readAloud` (default on), `accent` (card color), `q` (a specific question id), `onAnswer(result)`.

## Players (more than one child on a device)

Every child gets their own coins, age group, missed questions, and game progress. The core always works on the **active** child, so games don't change anything for this.

```js
// Show the picker when the game starts (only appears when there's more than one child, once per session)
A.whoIsPlaying().then(player => startGame());   // player = { id, name, avatar, age, coins }
A.whoIsPlaying({ force: true });                 // a "Switch player" button
A.players(); A.addPlayer('Sam', 'little', '🐸'); A.switchPlayer(id);
```

After a switch, reload the game's data (or the page), because the active child's save changed.

## Program reporting

Each game counts as 1 hour of virtual programming for a month when it has signups. `A.loadGame()` records a play automatically, so every game is logged per child, per month, with no extra code.

```js
A.playReport('2026-12');
// [{ child: 'p3k9x2ab1c', month: '2026-12', game: 'havenFort', age: 'middle', sessions: 4, first, last }, ...]
```

Child ids are random and names never appear in the report. **Not built yet:** sending this to the admin site. The plan is to post only these rows, tied to the family's signup, the same way the current games' access works.

## Rules every game follows

- **Coins:** 10 per right answer (`A.COINS.right`), 25 for finishing a level (`A.COINS.finish`). A wrong answer never costs coins.
- **Missed questions come back:** a wrong answer adds 1 to that question's miss count, and a right answer takes 1 off. A question's chance of being picked is weighted 1 + 2 × misses.
- **No repeats** within a play session until every question for that age and topic has been asked.
- **Always show the teach line** after an answer, right or wrong.
- **Read it to me:** show the 🔊 button on every question for ages 5–7. The built-in card shows it for every age.

## Saved progress

One key, `cypArcade`:

```json
{
  "age": "middle",
  "coins": 140,
  "misses": { "dep-002": 2, "res-011": 1 },
  "sound": true,
  "games": { "worryStorm": {}, "braveQuest": {}, "havenFort": {} },
  "arcade": { "v": 1, "asked": 40, "right": 31, "streak": 3, "bestStreak": 7,
              "topics": { "dep": { "asked": 9, "right": 7 } }, "byGame": {}, "owned": ["flag-gold"] }
}
```

Every write re-reads the newest save first, so two games (or two tabs) can't wipe each other. Older formats are converted automatically: Brave Quest's `"5-7"` / `"8-11"` / `"12+"` ages and its list of misses become the shared format.

## Question format

```js
{ "id": "dep-014", "topic": "dep", "ages": ["little", "middle"], "prompt": "...",
  "correct": "...", "wrong": ["...", "...", "..."], "teach": "...", "src": "new" }
```

- Never reuse or renumber an `id`, because missed-question tracking keys on it. New questions get the next number for their topic.
- Topics: `dep` deployment and homecoming, `mil` Guard life, `fee` feelings, `res` coping skills, `fri` friends and school, `rdy` be ready, `dig` online safety and OPSEC, `hlt` healthy habits, `mon` money smarts.
- `src` shows where a question came from: `worryStorm`, `braveQuest`, `holdSteady`, `missionReady`, or `new`. The 53 `new` questions haven't been reviewed yet.

## Offline caches

Every game on iowacyp.com shares one browser cache space. Each game's `sw.js` must only delete caches that start with its own name (`haven-fort-`, `arcade-hold-steady-`, `worry-storm-`, ...). The arcade copies use `arcade-` names so they never clear the live Hold Steady or Mission READY caches.
