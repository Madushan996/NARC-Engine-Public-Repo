NARC Genesys 5.2-PawnLane (development build: the 5.2 engine with the Pawn-Lane network, DRNNUE07)
UCI chess engine by Madushan Dissanayake, Sri Lanka

NARC Genesys is the next major public release of my NARC engine project (the previous release was NARC NEXT
4.1). The purpose of this project is to create a highly optimized and efficient chess engine from scratch, with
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

What is new in 5.5
5.5 keeps the 5.2 search and replaces its network with Pawn-Lane (format DRNNUE07), a design that adds
pawn-structure knowledge where it costs almost nothing at search time. It has no hidden layers.
- Main lane: the same Twin-Lane first layer as 5.2, 768 shared + 256 king-bucketed neurons per side.
- Pawn lane (64 neurons): passed, isolated, doubled, backward and connected pawns, and open and half-open files,
  for both sides. It depends on pawns only, so the engine computes it once per pawn structure and caches it.
- 32 output buckets, by piece count and pawn formation (closed, semi-closed, open, very open), so the value of the
  pieces can depend on the pawn structure.
It was trained on 270M positions, every label from my own engines (NARC Genesys and its predecessors, including
engine games from the CEDR collection relabelled by NARC Genesys 5.2), until the validation loss stopped improving
(16 epochs).
Results at 8+0.08:
- +11.5 +- 10.0 Elo against NARC Genesys 5.1 (SPRT, 1,396 games).
- +17.2 +- 11.8 against the threat-input TLH network (932 games).
- About 3601 +- 10 on the CCRL Blitz scale against nine CCRL-rated engines; 5.1 rated 3608 and 5.2 3604 in the same
  gauntlet.
The default hash table size is 256 MB (it was 16 MB), so long games no longer run out of table space when the GUI
does not set Hash.
