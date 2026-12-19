# Game 9 — engine review of `Game09.md`

Mojmir Hanes vs Beginner_2017, 0:2. Checked with **damleo** (commit `2a103fd`) and `run/model-12.nn`. The search is the same as for the earlier chapters: with default settings this build gives the numbers printed in the Game 10 report (re-checked on four positions).

## Verdict

The game record is right. The main line matches `Game09.agt` and the Little Golem record `game2455704.pdn` move for move, and every move in the main line and the variations is legal. All 10 diagrams (11 references, Diagr.5 being used twice) show the positions they should, the king in Diagr.9 included.

The chapter's tactics work as shown: the 10...d7b5!! combination, the 17.c3e5!! combination of Diagr.8–9, and the failure of the "cavalry attack" c3e5 & d4f6.

The engine's main addition is at the end of the game. After 10...d7b5!! White is two men down, but not lost: 13.h1h2!! lets Black make a king and take four men in all, but White makes a king too, and it captures four pieces in return, the black king among them. Both players missed it, and so does the chapter. The other findings are in the side analysis, where the same blow ...d7b5 turns up again and again. In order of importance:

| # | Where | The book says | The engine says | Kind |
|--:|:--|:--|:--|:--|
| 1 | 13.g2g3, Diagr.10 | "That's it." | 13.h1h2!! h3:h1 14.d7d8! exchanges four pieces for four and leaves White with the only king. 0.82, against 0.41 for the game's 13.g2g3 | Missed opportunity (White), omission |
| 2 | Diagr.5: 10...d7b5!! | Turns "a tough position into an easy win" | Because of 13.h1h2!! it is no better than 10...e8e7 (0.82 and 0.86) | Incorrect assessment |
| 3 | Diagr.7 line: 12...e7e5! | Black's reply to 12.b3a4 | 12...f7g6! 13.a4:a2 d7b5! is much stronger (0.54 against 0.95) | Missed opportunity (analysis) |
| 4 | Diagr.8: 16.b5b6 | Only 16...a8a7? is wrong; 16...a6b5 is about equal | 16...c6c4! is strong for Black (0.66). White should play 16.c3e5 at once (1.07) | Error (analysis) |
| 5 | 11.e2e5?! b6a5! | "Not easy for White to continue the offensive" | 11...a3b2! wins two men (0.43) | Missed opportunity (analysis) |
| 6 | Diagr.6: 11.c1b2! | "The calmest and most suitable move" | It allows 11...d7b5! (0.68). 11.e2d3 is better (0.88) | Incorrect assessment |
| 7 | 8.b2d4!??! | "I don't even know what annotation mark to give this move" | "?!": it costs White about 0.16 against 8.b2a3 | Incorrect assessment |

Details follow, then the smaller points, what the engine confirms, the editorial errata and a move-by-move table.

## How to read the numbers

- **Scale.** Every evaluation is White's expected score out of 2 (twice the engine's win chance plus its draw chance). 2.00 is a certain 2:0, 1.00 is a level game, 0.00 is a certain 0:2.
- **Won positions do not read 0 or 2.** damleo counts a win that is still many moves away partly as a draw. The final position of this game, with Black about to be three men up, reads 0.37.
- **Depth.** Numbers are from searches of 2,000,000 simulations unless marked "50k" or "200k". `damleo eval` uses 50,000 by default. The deeper numbers come from the same search code and model, run through a throwaway wrapper.
- **Play-out.** The engine plays both sides from a position until the game ends, with a draw called after 60 king moves in a row without a capture. A *standard* play-out takes the engine's most-searched move at 300,000 simulations. A *wide* play-out tries every legal move and takes the one whose resulting position looks best at 5,000 simulations. For finding 1 I also used other budgets. One play-out is one sample, not a proof.
- **Forced.** When I call a move forced, it is the only legal move in that position.
- **How far to trust it.** The engine often misses a sacrifice until it is played. `damleo eval` at its default setting does not find 13.h1h2 (it prefers 13.d7d8 and reads 0.55), and even the 2,000,000 search prefers 12...e7e5 to 12...f7g6. So for the positions that matter I also searched every legal move separately, and checked each line move by move. Differences under about 0.08 mean nothing.

## Findings in detail

### 1. Diagr.10: 13.h1h2!! keeps White in the game

At Diagr.10 Black is two men up, 13 against 11, and is about to take the man on d7. White played 13.g2g3, and the rest was simple for Black. But the d7 man is one step from becoming a king, and White can win the time for it:

```
13.h1h2!!  h3:h1      (forced; Black makes a king)
14.d7d8!   h1:e5      (forced; h1:e1:e3:e5 takes f1, e2 and e4)
15.d8:g8              (forced; d8:b8:b5:g5:g8 takes c8, b6, the king on e5 and g7)
```

Black's new king has to capture along a path that ends on e5, and there White's new king picks it up on its way from b5 to g5. White is left with a king and six men against nine men.

Black can trap the white king in turn, and the engine thinks that is best: 15...f7g6! 16.g8:g3 h8g7! 17.g3:g8 f8:h8 (both captures at the end are forced). That leaves seven men against six, with Black a man up (0.77).

| White's 13th move | 2M |
|:--|--:|
| **13.h1h2** | **0.82** |
| 13.d7d8 | 0.54 |
| 13.g2g3 (the game) | 0.41 |

At 50k every White move other than these reads 0.48 or less.

- After 13.h1h2, eight play-outs with different budgets gave four draws, three Black wins and one White win.
- After 13.g2g3, Black won both play-outs.
- 13.d7d8 on its own does make a king, but it is lost at once to 13...b6a5! 14.d8:b8 a8:c8 (both captures forced). Black won the play-out.

So White is still worse after 13.h1h2, but has real drawing chances. The sacrifice only works on this move: after 13.g2g3 the chance is gone.

### 2. Diagr.5: 10...d7b5!! is not yet "an easy win"

The combination is sound, and every White reply up to Diagr.10 is forced. 11...a3b2! is the right follow-up (0.84, against 0.96 for the next best, 11...e8e7, at 200k). But with 13.h1h2!! taken into account, its value is the same as that of the move it replaced:

- **10...d7b5**: 0.82
- **10...e8e7**: 0.86. One play-out was drawn and White won the other.

Both leave Black somewhat better. As a practical choice 10...d7b5 was excellent, since the defence is very hard to see. But the win came from 13.g2g3?, not from the combination alone.

10...e8e7 does not give up the idea, either. The engine's plan after it is to play ...d7b5 on the next move, when d5:d7 is answered at once by e7:c7. Findings 3, 5 and 6 are all versions of this.

### 3. Diagr.6–7: 12...f7g6! instead of 12...e7e5!

In the line 11.c1b2 b6a5 12.b3a4 the book plays 12...e7e5! and reaches Diagr.7. The engine has that as level (0.95). Black has a much stronger move:

```
12...f7g6!
13.a4:a2   d7b5!     (13.a4:a2 is forced)
14.d5:f7   b5:h3     (both forced; d5:d7:f7 takes two men, b5:b3:d3:f3:h3 takes four)
15.f7g8    e6e5!
16.g8:b8   e5:g3     (both forced; g8:e8:b8 takes two men, e5:e3:e1:g1:g3 takes four)
```

Black has ten men against a king and six men. Engine: 0.54 after 12...f7g6. Three play-outs gave two Black wins and a draw.

The point of 12...f7g6 is to clear f7. The white man must then capture twice and is drawn away to f7, while Black's man runs through White's weak light squares. That is exactly the theme of the chapter.

This also means that 11...b6a5!* is better than the engine first thinks (0.95). White should answer it not with 12.b3a4 but with 12.b3c4 (0.73).

### 4. Diagr.8: 16.b5b6 is a mistake, because of 16...c6c4!

The book shows that 16...a8a7? loses to 17.c3e5!!, and recommends 16...a6b5 with "an approximately equal position". The first half is right (see below). But Black has better than 16...a6b5:

```
16...c6c4!
17.d4:b4   a4:c2     (both forced; a4:c4:c2 takes two men)
18.b2:d2   a6:c6     (both forced)
```

The b6 man falls after all, and Black is a man up, 12 against 11. Engine: 0.66. Black won both play-outs. 16...a6b5 is 0.87; one play-out was drawn and White won the other.

So 16.b5b6 turns a level game into a worse one. The combination's key move works one move earlier: **16.c3e5!** d5:f5 17.b5:d5 (forced) is 1.07, and White won both play-outs.

### 5. 11.e2e5?! is refuted by 11...a3b2!

After 10...e8e7 11.e2e5?! the book gives 11...b6a5!, which is comfortable for Black (0.81). The combination from the game is much stronger, with the first two moves the other way round:

```
11...a3b2!
12.b3:b1   d7b5!     (12.b3:b1 is forced)
13.d5:d7   b5:f5     (both forced; b5:b3:d3:d5:f5 takes b4, c3, d4 and e5)
```

Black is two men up, 13 against 11, and this time h1h2 does not help White. Engine: 0.43 after 11...a3b2. Black won both play-outs. 11...d7b5 at once is also good (0.60).

### 6. Diagr.6: 11.c1b2! allows 11...d7b5!

The book calls 11.c1b2 the calmest move for White. The engine has it at 0.69, because of **11...d7b5!** 12.d5:d7 e7:c7 (both forced). Material is level at 14 each, but Black's men are active and White's light squares are weak (0.68 after the best reply, 13.d4d5). The two play-outs were split, one win each, so this is an edge and not a win.

White's best move is **11.e2d3** (0.88), which covers the weak squares first. 11...d7b5 is still Black's best answer, but now it gives only a small edge (0.87). One play-out was drawn and White won the other.

### 7. 8.b2d4!??!

8.b2d4 is 0.83. The "autopilot" move 8.b2a3 keeps the game level (0.99). So the move is a bold practical try that costs White something, and "?!" would be a fair mark.

Once it is played, 9.d3f5 is the right way to continue (0.87, the best move on the board). The engine even likes the break one move earlier: 8.d3f5 f6:f4:d4 (forced) is its highest-rated move (1.11). I would not recommend it on that evidence, because Black won both play-outs.

## Smaller points

- **7...c7a5.** The author now prefers 7...b6a5. The engine's first choice is the same move (84% of the search), but the difference is too small to matter (0.98 and 1.00).
- **9...e5:g5?!** is 0.92, against 0.86 for the game's 9...f6:f4!. The choice was right, though the margin is small.
- **Diagr.4** is close to level (0.93), so the engine does not share the author's dislike of Black's position. But White won both play-outs, and in each of them the c3 man was trapped and taken from d3, as the book says. The author's caution is fair.
- **14.e2d3** is called "indispensable". 14.b4b5 is at least as good (0.96 against 0.88).
- **14...c6c4.** White's "counter-strike" 15.c3e5 only holds the balance (0.94). 15.b4b5 is stronger (1.10).
- **14...e6d5** is 1.01. The engine prefers 14...f7d5 (0.88).
- **Diagr.6, "pieces on f6 and c6".** There is no black man on f6 in Diagr.6, because it went to f4 and was taken at move 10. Perhaps e6 is meant, or that Black needs to bring a man back to f6.

## Confirmed by the engine

- 10.c3e5! (after 9...e5:g5) is the only good move (0.92; the next best is 0.76 at 100k).
- 10...e8e7 is a good, solid move, and the c3e5 & d4f6 attack fails. After 11.c3e5 a3:c3 12.d4f6 d6:f4 13.f6:b8 a8:c8 Black is a man up (0.63; Black won both play-outs).
- 13.d5:f5?? loses to 13...d7d5 (0.65; Black won both play-outs). 13...f7d5 is just as good.
- 16...a8a7? 17.c3e5!! works as shown. Every move from 17...d5:f5 to 20.b6:b8 is forced except 18.d3d5, which is the only good move (1.54; the next best is 0.76 at 50k).
- Diagr.9 is winning for White (1.57; White won both play-outs). Black can trap the king with 20...f7g6 21.b8:g8 h8:f8 and stays a man down, as the book says.
- The final position is won for Black (0.37; Black won both play-outs). After 16.e5:e7 f7:d7 (both forced) it is 11 men against 8.

## Editorial errata

| Line | Issue | Suggested fix |
|--:|:--|:--|
| 54–58 | 8.b2d4!??! | See finding 7 |
| 101 | 11.e2e5?! b6a5! | See finding 5 |
| 102–106 | 11.c1b2! | See finding 6 |
| 114 | "pieces on f6 and c6": there is no black man on f6 | Author to check (see Smaller points) |
| 120 | 12...e7e5! | See finding 3 |
| 133–134 | "Indispensable", and the answer to c6c4 | See Smaller points |
| 139–158 | 16.b5b6 and the verdict on 16...a6b5 | See finding 4 |
| 170 | "An easy win" | See finding 2 |
| 180–184 | "That's it." and 13.g2g3 | See finding 1 |

Already changed in `Game09.md`: "than move c7a5" to "than the move c7a5"; "forcing to keep pieces" to "and to keep pieces"; "diagram 5" and "diagram 8" capitalised like the others; the full stop after 15...e7:c7 removed; tabs in moves 1–5 replaced by spaces. No moves, marks or verdicts were changed. `book.html` has not been exported again.

## Appendix: the main line move by move

Each number is the engine's evaluation after the move. The last column lists an alternative only where the 2M search rates it at least 0.08 better for the side to move.

| No. | White | 50k | 2M | Black | 50k | 2M | Engine prefers |
|---:|:---|---:|---:|:---|---:|---:|:---|
| 1 | g1g3 | 1.03 | 1.01 | g8h7 | 1.02 | 1.01 |  |
| 2 | d1b3 | 0.97 | 0.96 | b8b6 | 0.96 | 0.99 |  |
| 3 | d2b4 | 0.91 | 0.94 | d8a5 | 0.90 | 0.92 |  |
| 4 | e1e4 | 0.88 | 0.91 | e7e5 | 0.94 | 0.93 |  |
| 5 | b1a2 | 0.92 | 0.92 | b7a6 | 0.97 | 0.97 |  |
| 6 | c2a4 | 0.99 | 0.98 | a5:a3 | 0.99 | 0.98 |  |
| 7 | a2:a4 | 0.99 | 0.98 | c7a5 | 0.99 | 1.00 |  |
| 8 | b2d4!??! | 0.77 | 0.83 | a5:a3 | 0.77 | 0.83 | 8.b2a3 0.99; 8.d3f5 1.11 (finding 7) |
| 9 | d3f5?!!? | 0.88 | 0.87 | f6:f4! | 0.88 | 0.86 |  |
| 10 | f3:d5 | 0.88 | 0.86 | d7b5!! | 0.59 | 0.82 |  |
| 11 | d5:d7 | 0.59 | 0.82 | a3b2 | 0.55 | 0.81 |  |
| 12 | b3:b1 | 0.55 | 0.81 | b5:h3 | 0.55 | 0.81 |  |
| 13 | g2g3 | 0.44 | 0.41 | h3:f3 | 0.44 | 0.41 | 13.h1h2 0.82 (finding 1) |
| 14 | f2:f4 | 0.44 | 0.41 | e8e7 | 0.43 | 0.40 |  |
| 15 | f4e5 | 0.38 | 0.38 | e7:c7 | 0.37 | 0.37 |  |

The 50k column is what `damleo eval run/model-12.nn <record>` prints for the moves up to that point, converted as 2·win + draw. The marks are the chapter's. The gap between the two columns from 10...d7b5 to 12...b5:h3 (0.55–0.59 against 0.81–0.82) is 13.h1h2: the 50k search does not see it, and the 2M search does.
