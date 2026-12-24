# I tested my playtesting bots on two games I did not make

PlaytestAI sends bots through a Unity game and looks for bugs in what they record. On my own test level it scores well, but I planted those bugs. So I tried it blind on strangers' games.

**It found 4 of the 8 suspected bugs on the sealed lists, and 3 problems that were not on them.** It also raised many false alarms, and recorded one serious bug without telling anyone.

[Code on GitHub](https://github.com/Artsiom-beep/playtest-ai) · [The same tests in the project README](https://github.com/Artsiom-beep/playtest-ai#on-a-strangers-game)

![Diagram: falling into acid brings the player back to the checkpoint in 3 seconds; stepping off the edge means falling 36.6 kilometres in 60 seconds](endless-fall.svg)

## How the test was kept blind

1. One AI session read each game's code and files, and sealed a list of suspected bugs.
2. A second session, which had not seen the list, connected the bots and froze its rules.
3. 16 bots at a time played the final runs, on random seeds that had not been used for tuning.
4. The findings were written down, and only then was the list opened.
5. The first session checked the main numbers against the raw recordings.

The sealed lists are suspicions from reading code, not confirmed bugs. For Game A, the setup notes came from the author of the list and suggested the rules behind three of the four hits.

## The result depended on the game

**Game A: 4 of 6.** A small open-source adventure on two planets. 10 final runs of 120 seconds.

**Game B: 0 of 2.** A published Unity teaching project, with two large levels. 10 mixed final runs of 120 seconds and 35 runs of 90 seconds aimed at doors.

| Problem | Evidence from the runs | Found blind? |
|---|---|---|
| Game A: berries, the ship and a character can be used from far away | From over 6.5 m in 9 of 10 runs, 887 m at most | Yes, on the list |
| Game A: the shadow barrier stops nobody | 5 of 5 runs | Yes, on the list |
| Game A: the ship is repaired with too few star seeds | 4 repairs in 5 runs | Yes, on the list |
| Game A: the village can be reached without the bridge | 3 of 5 runs | Yes, on the list |
| Game A: the boulder puzzle solves itself after 4.4 seconds | 5 of 5 runs, nearest bot over 800 m away | Yes, new |
| Game B: a lift works only once (may be intended) | 8 of 11 presses ignored, in 3 of 5 runs | Yes, new |
| Game B: an enemy is given a destination while off its walkable area | 20 script errors in 1 of 5 runs, cause unknown | Yes, new |
| Game A: the shadow bog does nothing | 8 to 12 bots per run crossed it unharmed | No, missed |
| Game A: one star seed can be taken without its puzzle | Visible in the data, not reported | No, missed |
| Game B: some plants have no collision | 28 active colliders without a shape in Level 2 | No, missed |
| Game B: the player may be able to die twice | Weak suspicion | No, not tested |
| Game B: no kill zone under the island | 336 falls in 5 runs | No, seen after opening the list |

Two bots in Game A also got wedged in tree crowns until they gave up. The project README mentions them as a further find. They are not counted here, because this does not prove there is no way out.

## The edge with nothing under it

In Level 2 of Game B, bots stepped off the island and fell forever. To rule out a side effect of the bots, I had this repeated in the original scene with one player and no PlaytestAI objects. A script steered her through the game's own input.

**Off the edge:** she fell 36.6 km in 60 seconds. Her health stayed full, and the game never counted her as dead or brought her back. The edge is about 4 seconds on foot from a checkpoint.

**Into acid, as a control:** she died and was back at the checkpoint within 3 seconds. Death and respawn work in this scene; nothing triggers them below this edge.

One automatic run at one place on the edge. No person has tried it by hand yet.

## What went wrong

**39 of 41** findings in the mixed final runs of Game B were judged false. Most were bots pushing against shut doors, standing in corners, or walking off the edges of rocks.

- **At first the tool was useless in Game B.** Bots fell through floors or stood on the scenery, and all 26 to 73 findings per run were false. The setup was fixed before the blind runs.
- **The endless fall was in the data all along.** The tool recorded it but did not show it, and the AI agent did not look.
- **Things that fail to happen are hard to notice.** Bots crossed the harmless bog, but nobody had written a rule that it should hurt them.
- **The sealed list had an error too.** It said Level 1 had no broken colliders. The second session counted 15.
- **Game A had false alarms as well.** Three were reports of stuck bots. Many weak physics warnings were never reviewed one by one.

## What changed in the tool

- It now lists expected events that never happened, which exposes problems like the bog.
- It reports colliders that have no shape.
- A game can say when a character is not under control, so a death animation is not mistaken for a hole in the floor.
- On new seeds of Game B, findings per run fell from 2.0 to 1.0 in Level 1 and from 6.2 to 4.6 in Level 2. The rest were still reports of stuck bots.
- Bots with a goal now give up when they get nowhere for 6 seconds. One false alarm at a shut door, seen in 7 of 10 runs before, did not appear in 10 later runs.

These improvements were measured on the same game that prompted them, so they do not show how the tool will do on a third one.

---

AI agents wrote the code, ran the tests and drafted this page. I chose the direction and approved the downloads and test runs.

Tested on 23 and 24 December 2026. The games are not named because their authors have not been told about the findings yet.
