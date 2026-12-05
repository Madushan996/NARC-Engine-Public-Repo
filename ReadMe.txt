NARC Singularity 6.1
UCI chess engine by Madushan Dissanayake, Sri Lanka

NARC Singularity is the sixth generation of my NARC chess engine project. It keeps the search of NARC Genesys 5.2
(with its long-time-control fixes and Syzygy support) and replaces the evaluation with a new NNUE architecture,
Sentinel, designed to avoid losses and to play concrete chess while keeping the evaluation fast (no hidden layers).

What is new in 6.1
Version 6.1 keeps the search and the network architecture of 6.0 and the same 1.27 billion training positions,
but the network was trained again with a simpler recipe: the plain squared-error loss, no extra game-result or
draw targets, and no weight averaging. Controlled experiments showed that 6.0's training recipe, not its
architecture, was holding the network back. With the same data and the same simple recipe, the Sentinel
architecture plays level with the earlier Pawn-Lane network. Retrained this way on the 1.27B positions, the
network fits the data 3.5% better and plays clearly stronger. The draw head is kept in the file but was not
trained, and it does not affect play.

Results at 8+0.08 (one thread):
- Against NARC Singularity 6.0: +24.6 +- 12.6 Elo (SPRT, 764 games; the same search, only the network differs).
- Against nine CCRL-rated engines: about 3643 +- 12 on the CCRL Blitz scale (1,008 games), where 6.0 rated
  3628 +- 13 in the same test.
Long time controls have not been measured yet.
The default hash table size is now 256 MB (it was 16 MB), so long games no longer run out of
table space when the GUI does not set Hash.

What is new in 6.0
The Sentinel network (format DRNNUE08) has no hidden layers: every addition is either cached or free.
- Main lane: a Twin-Lane first layer, 768 neurons shared by every king position plus 256 neurons for 16 king
  buckets, per side.
- Pawn lane (64 neurons): pawn-structure features (passed, isolated, doubled, backward and connected pawns, open
  and half-open files), recomputed only when the pawns change.
- King-pawn lane (32 neurons): concrete facts that decide many lost games. These are how good each king's pawn
  shelter is, which enemy pawns storm it and whether they are blocked, whether the king's file is open, whether a
  passed pawn outruns the defending king (the rule of the square), and how close its own king is. It is
  recomputed only when pawns or kings move.
- 32 output buckets, by piece count and pawn formation (closed, semi-closed, open, very open), so piece values
  depend on the pawn structure.
- A draw head that estimates the chance of a draw from the two cached lanes. It is stored in the network for
  future use (loss aversion) and does not affect play in 6.0.
Training aimed to get the most out of every position:
- a loss that weighs large evaluation errors more;
- a game-result head and the draw head as extra targets;
- averaged (EMA) weights.

Training data. Earlier NARC networks were trained only on positions labelled by my own engines (about 270M
positions in total). For 6.0 I added 1.0 billion positions from rated Lichess games, evaluated by Lichess's
Stockfish analysis, from the Lichess fishnet-evals database (CC0, by Lichess). The 270M positions labelled by my
own engines are included unchanged. Positions in check, positions where the next move was a capture or promotion,
the opening plies and duplicate positions were removed, and Stockfish's scores were scaled to NARC's own
evaluation scale. This is the first NARC network that learned from another engine's evaluations; I thank the
Lichess team and the Stockfish authors for making this data freely available. The network was trained on cloud
GPUs (1.27 billion positions, 5 epochs).

Results at 8+0.08 (one thread):
- Against NARC Genesys 5.1: +21.0 +- 10.8 Elo (SPRT, 1,124 games).
- Against the Pawn-Lane development network: +15.1 +- 13.6 Elo (716 games).
- Against nine CCRL-rated engines: about 3628 +- 13 on the CCRL Blitz scale (1,008 games), where 5.1 rated 3608
  and 5.2 rated 3604 in the same test.
Long time controls have not been measured yet.

History: NARC Genesys (5.0 - 5.2)
NARC Genesys was the previous major release of my NARC engine project (before it came NARC NEXT 4.1). The purpose of this project is to create a highly optimized and efficient chess engine from scratch, with
some AI help. It was carried out as an individual project, and it helped me get into chess engine development.
During development I gathered a lot of knowledge about engines and gained a good understanding of the factors
that contribute to a chess engine's strength. With AI assistance I was able to test hundreds of ideas very
quickly, within a span of just three months. Every idea was tested with SPRT matches, and most of them had to be
rejected. Many of the early tests were done without a proper understanding of what I was doing, and they wasted
a lot of compute in the early stages of the project. In my tests, the main strength improvements came from
choosing high-quality training data and from optimizing the NNUE architecture.

NARC Genesys is completely rewritten and can be considered a full re-implementation of the original NARC engine.
It went through a process of iterative self-improvement, starting from a hand-crafted evaluation (HCE). The
final NNUE was trained on a mixture of high-quality, filtered training positions: positions from the engine's own
self-play, and positions taken from licensed data sources. To prevent any knowledge distillation from other
authors' engines, the positions were relabelled by my own engines, mostly by NARC Genesys itself during its
development. Obtaining high-quality and diverse data was one of the primary objectives of this project. Human
games from Lichess were also used, but only filtered, high-quality positions went into the final corpus, and
they were relabelled by the best version of the engine at that point.

This is an individual project carried out in a compute-constrained environment, so using compute resources
efficiently was one of the biggest challenges. Development followed an iterative cycle. The first NNUE was
trained on only 1M self-play positions, and it outperformed the HCE version by roughly 100 Elo. The same process
was then repeated with the dataset growing step by step. The label quality of each new corpus also improved,
because each time a newer, stronger version was used to produce self-play data or to relabel the data.

The networks of most other 3500+ engines are trained on billions, or even hundreds of billions, of positions.
NARC Genesys was trained on only about 251M high-quality positions, and yet it competes with those engines:
its estimated strength is about 3600 on the CCRL Blitz scale. The engine has not yet hit a strength wall;
further development is currently limited by access to compute resources and by my own understanding.

What is new in 5.1
Version 5.1 keeps the same 249M training positions but uses a network four times wider (1024 neurons per side
instead of 256), trained from scratch; it evaluates positions more accurately, at the cost of some speed. The
search also orders quiet moves better: their history is now kept separately depending on whether the moving piece
and its destination square are under attack. Together these make 5.1 about 30 Elo stronger than 5.0 in direct
games, and its estimated strength is about 3608 on the CCRL Blitz scale. As before, every training label comes
from my own engines.

What is new in 5.2
A new network architecture, TLH (Twin-Lane + Hidden). Its first layer has two lanes: a shared lane of 768 neurons
that is the same for every king position, and a king lane of 256 neurons that depends on where the king stands
(16 king buckets). On top of the usual linear output, a small hidden network (1024 -> 16 -> 32 -> 1 for each
output bucket) learns how features interact. The network has a third of the first-layer weights of 5.1's
(3.74M instead of 12.58M), and it was trained from scratch on 251M positions, again with labels from my own
engines only. Its validation loss is 4.6% below that of 5.1's network. It runs about 22% slower than a plain
network of the same width; in an 822-game test at a short time control (8+0.08) it played level with 5.1's network
(-1 Elo, +-17), and its strength at long time controls has not been measured yet.

Long CCRL 40/15 games showed that 5.1 could lock its evaluation at 0.00 in endgames it was losing. The cause was
the correction history, which adjusts the network's evaluation from search results: it also learned from
repetition draws, could shift an evaluation by up to four pawns and kept everything for the whole game. 5.2
does not learn from draw scores, caps each correction at 1.28 pawns and lets old corrections fade at each move.
It also counts repetitions with the game history properly (threefold), verifies deep null-move cutoffs (zugzwang),
and supports Syzygy endgame tablebases (UCI option SyzygyPath; probing code: Fathom, MIT licence).
