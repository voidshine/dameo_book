# Game 10 — engine review of `Game10.md`

Kirin vs Beginner_2017, 1:1. Checked with **damleo** and `run/model-12.nn`, using the same search as for the earlier chapters (commit `7407e6e`). The engine has moved on since (to `cd78be1`), but with model-12 and default settings its `eval` gives exactly the same numbers as before; I re-checked this on eight positions.

## Verdict

The game record is right. The main line matches `Game10.agt` and the Little Golem record `game2554547.pdn` move for move, and every move in the main line and the variations is legal. The diagrams could not be checked: the chapter has 28 diagram labels but no images yet, and `Game10.agt` has no diagram numbers. Appendix B lists the position each label stands for.

**Move numbers.** From 21...e5:e3 (line 167) to the end, every move number in the chapter is one too high, in the move lines and in the prose. This report uses the record's numbers throughout, so its 43.f7b7 is the chapter's `44.f7b7`. The errata list every place.

The endgame analysis, which is the heart of the chapter, is confirmed almost move for move:
- Diagr.19 is a difficult ending in which only White can win.
- 38.h6h8 is neutralised by 38...e5a1.
- 39.h6h8 was stronger than the game's 39.h1h5.
- In the Diagr.22 notes, 41.h1d5!! and 43.c6f3!! are the only winning moves.
- The Diagr.26 / Diagr.28 pair is exactly right: the same position is won with Black to move and drawn with White to move.

The engine's main addition comes straight out of that pair. In the game White could have reached Diagr.26 with Black to move, and missed it. In order of importance:

| # | Where | The book says | The engine says | Kind |
|--:|:--|:--|:--|:--|
| 1 | 43.f7b7 (printed `44.`), Diagr.28 | "Kirin really was feeling how to win"; the draw follows because White is to move | 43.f7d5! wins: 43...a3a1 44.d5b7 is Diagr.26 with Black to move | Missed opportunity (White), omission |
| 2 | Diagr.14: 26...f5f4! (printed `27...`) | Tempo matters more than the h6 man | 26...h6g5 keeps the game level (1.06). After 26...f5f4 White is clearly better (1.50), and the hard ending follows | Incorrect assessment |
| 3 | 15.c4b5!?, 16...b7b6 | A clever reply to the problem of Diagr.4 | 15.c4b5 is no better than the rejected 15.b1e4 (0.61 against 0.69; 15.g2g3 is 0.93). 16...d5c4! would have kept Black a man up | Incorrect assessment, missed opportunity (Black) |
| 4 | Diagr.5: the 15.b1e4? line | "0:2" | The loss comes from 19.c2e4? at the end of the line. After 19.g2h3 White is worse but playing | Error (analysis) |
| 5 | Diagr.8–10: 19th and 20th moves | 19...h7h4 and 19...h5h4 are worse than 19...c6e4; 20.f4g5!! "flips the game on its head" | All three 19th moves score the same, and Diagr.9 rests on a later mistake. White was not worse before 20.f4g5 | Incorrect assessment |

Details follow, then the smaller points, what the engine confirms, the editorial errata, a move-by-move table and the diagram list.

## How to read the numbers

- **Scale.** Every evaluation is White's expected score out of 2 (twice the engine's win chance plus its draw chance). 2.00 is a certain 2:0, 1.00 is a level game, 0.00 is a certain 0:2.
- **Won positions do not read 0 or 2.** damleo counts a win that is still many moves away partly as a draw. In this game's endings a won position reads about 1.8–1.9 and a dead draw reads exactly 1.00. A long ending in which White has the better chances, such as Diagr.19, reads about 1.65.
- **Depth.** Numbers are from searches of 2,000,000 simulations unless marked "50k". `damleo eval` uses 50,000; the deeper numbers come from the same search code and model run with a larger budget through a throwaway wrapper. The appendix gives both.
- **Play-out.** The engine plays both sides from a position until the game ends. A *standard* play-out takes the engine's most-searched move at 300,000 simulations. A *wide* play-out tries every legal move and takes the one whose resulting position `damleo eval` likes best. One play-out is one sample, not a proof.
- **Forced.** When I call a move forced, it is the only legal move in that position.
- **How far to trust it.** The engine's first choice can hide a stronger move it has not searched much. At Diagr.22 it spends most of its time on 39.h1a1 and 39.h1c1, and only a separate search of 39.h6h8 shows that the book is right (1.80 against 1.66). So each finding below rests on a line I checked move by move, with play-outs. Differences under about 0.08 mean nothing.

## Findings in detail

### 1. 43.f7b7 lets the win go: 43.f7d5!

The book explains the ending with two positions that differ only in who is to move. Diagr.26 (Black to move) is won for White, and Diagr.28 (White to move) is a draw. It says that in the game "Kirin really was feeling how to win after all", and that the result "hung by such a fine thread".

The engine agrees with both verdicts:
- **Diagr.26** is 1.85. White won both play-outs, and every Black move loses.
- **Diagr.28** is 1.31, and both play-outs were drawn. Each of the book's five White tries ends in a dead draw (1.00). The game's 44.b7h1 is the only move that keeps any chances.

But White did not have to arrive with the move. After 42...a8:c8 the king on f7 can spend one move more on its way to b7:

```
43.f7d5!   a3a1
44.d5b7              Diagr.26, with Black to move
```

Black's other replies fail too. Every one is 1.81 or more at 50k, for example 43...c8b7 44.h7h8 and 43...a3c1 44.d5a8. Engine: 1.82 after 43.f7d5, which took 98% of the search. White won both play-outs. No other 43rd move scores more than 1.37, and the game's 43.f7b7 is 1.32.

This is the same waiting move the book finds in the Diagr.22 notes: there too the king goes to d5 (41.h1d5!!) before it goes to b7.

The rest of White's ending was good enough. 39.h1h5 was not the best move, as the book says, but White was still winning after it. The play-outs from Diagr.19, Diagr.20, Diagr.27 and from the position after 39.h1h5 were all won by White. The win was lost at move 43.

### 2. Diagr.14: 26...f5f4! costs the balance

At Diagr.14 Black is a man up (10 against 9) after 24.h1h2!. The book says Kirin guessed "that I wouldn't waste a tempo saving the unnecessary h6 piece. In such a critical position, tempo is more important!" Black then gives up three men with 26...f5f4! 27.h5:h7 f4f3! 28.f2:f4 f8g7!!.

The engine would have saved the man:

- **26...h6g5**: 1.06, with 98% of the search. Both play-outs were drawn.
- **26...f5f4**: 1.50, the 15th of Black's 24 moves at 50k. White won both play-outs.

The engine's number does not fall back once the sacrifices are on the board. It is 1.50 after 26...f5f4, 1.61 after 28...f8g7 and 1.65 at Diagr.19. The difficult ending that the book describes from Diagr.19 is the price of this plan.

Inside the plan, 27...f4f3! is the best move (1.50, 86% of the search). 28...f8g7!! (1.61) is no better than 28...e3e2 at once (1.50).

White's 26.g4h5 (1.07) is what made 26...h6g5 possible. 26.h3h5 (1.25; the play-out was drawn) was more accurate.

### 3. Diagr.4: 15.c4b5!? and the missed 16...d5c4!

The book rejects 15.b1e4? (Diagr.5) and admires 15.c4b5!?, after which "there's a threat of an invasion on square b8".

At Diagr.4 the engine has 0.92. Its move is **15.g2g3** (0.93, with 88% of the search). Both of the book's moves are worse: 15.b1e4 is 0.69, and 15.c4b5 is 0.61.

15.c4b5 gives up a man (15...b6:b4), and 16.b1e4 then attacks f4. The game's 16...b7b6 guards b8 but hands the man back: 17.e4:g4 takes f4 and leaves 13 men each (0.79).

Black had **16...d5c4!** (0.59, 99% of the search):

```
16...d5c4!
17.e4:g4   c4:e2      (c4:e4:e2, forced)
18.e1:e3
```

The c4 man takes d4 and e3, White takes one back, and Black stays a man up, 12 against 11. Black won the play-out. White's only other capture at move 17, 17.e4:e6, gets 2% of the engine's search.

### 4. Diagr.5: the 0:2 depends on 19.c2e4?

The line 15.b1e4? h6h4! 16.e4:g4 h4:f2 17.d1e2 h5h4 18.e2:g2 h4:f4 19.c2e4 b6c5! does end lost for White: 0.24 at Diagr.5, and Black won the play-out.

But the loss comes at the end of the line. 19.c2e4 is 0.25, while 19.g2h3 (0.61) keeps White in the game. 15.b1e4 is a poor move, but not a losing one.

### 5. Diagr.8 to Diagr.10: no turning point at move 20

At Diagr.8 (0.83) the book weighs three moves and keeps one:

- **19...h5h4** is called "disadvantageous", because of 20.h3:h5 h6:h4 21.g2h3 h4:h2 22.h1:h3. The engine has 0.95 at the end of that line.
- **19...h7h4** leads to Diagr.9, where "White is most likely close to winning". 19...h7h4 itself is 0.97, and 20.h1h2! is the right reply (0.98). But Diagr.9 (1.34; White won both play-outs) only comes about because of **20...c6e4?**, the 24th of Black's 25 moves at 50k (1.36). 20...b6a5 (0.97) holds.
- **19...c6e4**, the game move, is 0.97.

So all three score the same. The engine's move is **19...b6a5** (0.82), which keeps Black's small edge.

The book then says Black's position was improving until "Kirin finds a brilliant opportunity to flip the game on its head" with 20.f4g5!!. The engine has 0.97 before the move and 0.91 after it, and 20.g2g3 (0.98) is just as good. Black won the play-out after 20.f4g5. It is a sound and clever move, but there was nothing to flip: the change came a move earlier, when 19...c6e4 let White level (0.83 to 0.97). The follow-up 21.d3e4! is confirmed as the only good move (0.92; the next best is 0.78).

## Smaller points

- **Opening.** The book's suggestion 4.g1h2 g8h7 5.g2h3 (0.97) is no better or worse than the game's 4.g3h4 (0.95). 6.g2e4, "beyond my comprehension", is one of the engine's first choices (0.95, level with 6.e1e2).
- **18.d1b3!** (after 17...h6h4?) is good, but 18.c2b3 is a little better (1.27 against 1.18).
- **Diagr.12 line (24.g5f6):**
  - 24...f8g7! (1.13) is slightly weaker than 24...d6e5 (1.04).
  - 25.h3f5 (0.87) is weaker than 25.g4f5 (1.14).
  - At Diagr.12, 26.f5f7 a3a2 does give Black a king, but after 27.f7:d5 (forced) White is better (1.33). The answer to 26.f5f7 is 26...e3d2 (0.89 at 50k).
- **Diagr.13**, "I cannot say objectively". The engine leans to White (1.44) because of 28.c2b3 (1.65 at 50k; White won the wide play-out). After 28.d1b3 (0.92 at 50k), Black won the standard play-out. So the book's caution is fair.
- **34...a1:a4.** The book calls it "a lucky chance" that the black king is not captured. In fact Black had two captures to choose from. The other, 34...a1:b4, lets the white king take it at once (35.f8:h2, through d8, b8 and b2; 1.91). Black chose correctly.
- **Diagr.23.** The most stubborn defence is 41...c6c1 (1.83), not 41...c6b7. It loses to 42.d5a8 (White won both play-outs).
- **Diagr.24.** 42.d5f7 is a simpler win than 42.d5c6 (1.94). After 42...b7:g7 (forced) 43.h7:f7, the f7 man becomes a king next move.
- **Diagr.26.** The book's three replies all lose as shown (1.92, 1.88 and 1.98). The most stubborn reply, 44...a1b1, also loses, to 45.b7a8 (White won both play-outs).
- **45.h1a8.** Both 45.h1a8 and 45.h1h6 (1.32) draw, and every other White move loses (0.20 or less at 50k). "In this instance, zugzwang is in Black's favour" is exactly right.

## Confirmed by the engine

- 17...h6h4? loses ground (1.25), and 17...b4a3! is the best move (0.79). Diagr.7 is 1.18; the play-outs gave one draw and one White win.
- 21.d3e4! is the only good move.
- Diagr.11: 23...h7h5!? is the risk the author admits (1.22, against 0.91 for 23...b6b5 and 0.94 for 23...b6a5). After 23...b6a5 the engine's first choice is 24.g2f3, the exchange the author recommends for White.
- 24.h1h2! and 25.h2h4! are the best moves, and 25.g4h5 (0.78) is "not in White's interest".
- 24.h3f5 d6e5 25.f5:d5 h5:f5 leaves Black comfortable (0.98; Black won the play-out).
- 27...f4f3!, 29...e3e2 and 30.d1b3! are the best moves.
- Diagr.17–18: 32...e2f1?? 33.g2f3 loses the new king (1.73), and 32...a4b3?? 33.f7g8 loses (1.89; White won the play-out). 33.a1a2!! works (1.64), though 33.g2f3 is just as good (1.65).
- Diagr.19: only White can win (1.65; White won both play-outs), and h2b8 is a real threat (35...a8b7? is 1.79).
- Diagr.20–21: 38.h6h8 e5a1 39.h8:b8 a8:c8 is a draw (1.31; both play-outs drawn). 40...a1a8?? 41.h7h8 wins for White (1.91; White won both play-outs), and 40...a1h8 draws.
- Diagr.22: 39.h6h8 is the strongest move (1.80 against 1.66 for 39.h1h5).
  - 39...c7c6 is the only move that does not lose at once (every other move is 1.87 or worse at 50k).
  - 41.h1d5!! is the only winning move (the next best is 1.36 at 50k). 41...c6a8, 41...c6c3 and 42...b7a8 lose to h7h8 as shown.
  - 42...b7b2! is the only move. 43.c6a8 b2h8 and 43.h7h8 b2c1 are draws (1.00).
  - 43.c6f3!! is needed: the standard play-out tried 43.c6e4 and only drew. 43...b2b7 44.f3f7 wins as shown.
- Diagr.28 is a draw, and the game's 44.b7h1 is White's only try with chances. The final position is a draw (1.00).

## Editorial errata

| Line | Issue | Suggested fix |
|--:|:--|:--|
| 167–482 | From `22... e5:e3` on, every move number is one too high: the record's 21st move pair is 21.d3e4 e5:e3. This covers the move lines and the prose on lines 187, 197, 210, 297, 367, 395, 403, 407, 415, 428–430 and 469–473 | Subtract one from every number from line 167 on (21...e5:e3, 22.d2c3 h5:f5 … 46.a8:d8) |
| 119 | `18....` has four dots | `18...` |
| 120 | A stray full stop after the bold line `**19.e3f4 ...**.` | Remove it |
| 445 | `40....` has four dots | `39...` once renumbered |
| 482 | `**47.a8:d8.**` has a full stop inside the bold. The record also has a last move, 46...h1e4, before the draw | `**46.a8:d8   h1e4**`, or drop the full stop |
| 375 | 38.h2h1 (printed `39.h2h1!`) is marked `!!` in `Game10.agt` | Make the two agree |
| 178, 253, 290, 297 | "a8-c8" and "a1-c1" use a hyphen; lines 278, 326 and 338 write "a8–c8" with an en dash | Pick one |
| 395, 407, 469–473 | A result after a move is written " - 2:0" here, but " – 2:0" on lines 367, 403, 415 and 428–430 | Pick one |
| 455–464 | The comment on Diagr.28 | See finding 1 |
| 246–253 | "Tempo is more important" | See finding 2 |
| 86–96 | 15.c4b5!? and 16...b7b6 | See finding 3 |
| 73–82 | The 15.b1e4? line | See finding 4 |
| 124–160 | Diagr.8 to Diagr.10 | See finding 5 |

The chapter has 31 diagram labels (28 diagrams, three of them shown twice), none with an image yet, and `Game10.agt` has no diagram numbers. Appendix B gives the position each label follows in the text.

## Appendix A: the main line move by move

Each number is the engine's evaluation after the move. The last column lists an alternative only where the 2M search rates it at least 0.08 better for the side to move. Move numbers follow the record.

| No. | White | 50k | 2M | Black | 50k | 2M | Engine prefers |
|---:|:---|---:|---:|:---|---:|---:|:---|
| 1 | f2g3 | 0.97 | 0.97 | b8b6 | 0.96 | 0.97 |  |
| 2 | e2g4 | 0.95 | 0.96 | d8g5 | 0.98 | 0.99 |  |
| 3 | g4:g6 | 0.98 | 0.99 | f6:h6 | 0.98 | 1.00 |  |
| 4 | g3h4 | 0.94 | 0.95 | g8h7 | 0.94 | 0.97 |  |
| 5 | b2d4 | 0.93 | 0.93 | d7d5 | 0.94 | 0.94 |  |
| 6 | g2e4 | 0.94 | 0.95 | f7g6 | 0.98 | 0.98 |  |
| 7 | g1h2 | 0.99 | 0.97 | g6h5 | 0.96 | 0.97 |  |
| 8 | h2h3 | 0.98 | 0.97 | e6e5 | 1.03 | 0.99 |  |
| 9 | e4:e6 | 1.03 | 0.99 | e7:e5 | 1.02 | 0.99 |  |
| 10 | c3c4 | 0.97 | 0.94 | h6g5 | 0.94 | 0.93 |  |
| 11 | h4:h6 | 0.94 | 0.93 | h7:h5 | 0.94 | 0.93 |  |
| 12 | h3g4 | 0.91 | 0.91 | g5:g3 | 0.91 | 0.91 |  |
| 13 | f3:h3 | 0.91 | 0.91 | g7h6 | 0.91 | 0.91 |  |
| 14 | f1g2 | 0.89 | 0.90 | c7f4 | 0.90 | 0.92 |  |
| 15 | c4b5!? | 0.61 | 0.61 | b6:b4 | 0.61 | 0.61 | 15.g2g3 0.93 (finding 3) |
| 16 | b1e4 | 0.63 | 0.60 | b7b6 | 0.79 | 0.79 | 16...d5c4 0.59 (finding 3) |
| 17 | e4:g4 | 0.80 | 0.79 | b4a3! | 0.76 | 0.79 |  |
| 18 | e1f2 | 0.72 | 0.72 | h8h7 | 0.84 | 0.75 | 18.g2f3 0.80 |
| 19 | e3f4 | 0.85 | 0.83 | c6e4 | 0.91 | 0.97 | 19...b6a5 0.82 (finding 5) |
| 20 | f4g5!! | 0.84 | 0.91 | e4:c4 | 0.84 | 0.91 |  |
| 21 | d3e4! | 0.92 | 0.92 | e5:e3 | 0.92 | 0.92 |  |
| 22 | d2c3 | 0.94 | 0.92 | h5:f5 | 0.94 | 0.92 |  |
| 23 | c3:g5 | 0.94 | 0.92 | h7h5!? | 1.19 | 1.22 | 23...b6b5 0.91 |
| 24 | h1h2! | 1.26 | 1.23 | h5:f5 | 1.26 | 1.23 |  |
| 25 | h2h4! | 1.27 | 1.23 | b6a5! | 1.26 | 1.24 |  |
| 26 | g4h5 | 1.24 | 1.07 | f5f4! | 1.43 | 1.50 | 26.h3h5 1.25; 26...h6g5 1.06 (finding 2) |
| 27 | h5:h7 | 1.44 | 1.50 | f4f3! | 1.42 | 1.50 |  |
| 28 | f2:f4 | 1.43 | 1.50 | f8g7!! | 1.53 | 1.61 | 28...e3e2 1.50 |
| 29 | h7:f7 | 1.53 | 1.61 | e3e2 | 1.57 | 1.61 |  |
| 30 | d1b3! | 1.62 | 1.63 | a3:c3 | 1.63 | 1.63 |  |
| 31 | c2:c4 | 1.63 | 1.63 | a5a4 | 1.61 | 1.65 |  |
| 32 | h3h5 | 1.47 | 1.61 | a4a3 | 1.46 | 1.64 |  |
| 33 | a1a2!! | 1.61 | 1.64 | a3:a1 | 1.62 | 1.64 |  |
| 34 | f7f8 | 1.64 | 1.65 | a1:a4 | 1.63 | 1.65 |  |
| 35 | f8:h2 | 1.64 | 1.65 | a4f4! | 1.65 | 1.65 |  |
| 36 | h4h6 | 1.66 | 1.66 | f4g3 | 1.66 | 1.65 |  |
| 37 | h5h7 | 1.67 | 1.66 | g3e5 | 1.66 | 1.66 |  |
| 38 | h2h1! | 1.67 | 1.66 | e5c7 | 1.66 | 1.66 |  |
| 39 | h1h5 | 1.66 | 1.66 | c7b8 | 1.66 | 1.66 | 39.h6h8 1.80, as the book says |
| 40 | h5f7 | 1.65 | 1.66 | b8b2! | 1.65 | 1.66 |  |
| 41 | h6h8 | 1.44 | 1.75 | b2a3! | 1.44 | 1.79 |  |
| 42 | h8:b8 | 1.44 | 1.80 | a8:c8 | 1.45 | 1.80 |  |
| 43 | f7b7 | 1.25 | 1.32 | a3a1 | 1.22 | 1.31 | 43.f7d5 1.82 (finding 1) |
| 44 | b7h1 | 1.22 | 1.32 | a1h8 | 1.21 | 1.32 |  |
| 45 | h1a8 | 1.01 | 1.00 | h8:h1 | 1.00 | 1.00 | 45.h1h6 1.32, also a draw |
| 46 | a8:d8 | 1.00 | 1.00 | h1e4 | 1.00 | 1.00 |  |

The 50k column is what `damleo eval run/model-12.nn <record>` prints for the moves up to that point, converted as 2·win + draw. The marks are the chapter's. In the ending the 50k search is often short of depth: after 41.h6h8 it reads 1.44 where the 2M search reads 1.75.

## Appendix B: the diagram positions

Where each label stands in the text, by the record's numbering. "Line" means a variation, not the game.

| Diagr. | Position after | Diagr. | Position after |
|--:|:--|--:|:--|
| 1 | 4...g8h7 | 15 | 28.f2:f4 |
| 2 | 6...f7g6 | 16 | 29...e3e2 |
| 3 | 13...g7h6 | 17 | 31...a5a4 |
| 4 | 14...c7f4 | 18 | 32...a4a3 |
| 5 | 19...b6c5, line 15.b1e4 | 19 | 35.f8:h2 |
| 6 | 17.e4:g4 | 20 | 37...g3e5 |
| 7 | 19.b3:b7, line 17...h6h4 | 21 | 39...a8:c8, line 38.h6h8 |
| 8 | 19.e3f4 | 22 | 38...e5c7 |
| 9 | 23.h3:h7, line 19...h7h4 | 23 | 41.h1d5, line 39.h6h8 |
| 10 | 19...c6e4 | 24 | 42.d5c6, same line |
| 11 | 23.c3:g5 | 25 | 43.c6f3, same line |
| 12 | 25...e8e7, line 24.g5f6 | 26 | 44.f3b7, same line |
| 13 | 27...b6a5, same line | 27 | 40...b8b2 |
| 14 | 26.g4h5 | 28 | 43...a3a1 |
