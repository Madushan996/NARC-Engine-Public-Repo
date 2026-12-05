NARC Singularity @VERSION@
UCI chess engine written in C++ by Madushan Dissanayake, Sri Lanka.
The sixth generation of the NARC engines (previous: NARC Genesys 5.0-5.2; before them, NARC NEXT 4.1).

Version 6.1 retrains the Sentinel network with a simpler recipe (plain squared-error loss, no extra targets, no
weight averaging) on the same 1.27 billion positions. Strength at 8+0.08: +24.6 +- 12.6 Elo against NARC
Singularity 6.0 (SPRT, 764 games; same search) and about 3643 +- 12 on the CCRL Blitz scale (gauntlet against nine
CCRL-rated engines, 1,008 games; 6.0 rated 3628 the same way).

Version 6.0 introduced the Sentinel NNUE (format DRNNUE08), built to avoid losses and play concrete chess:
  - a Twin-Lane first layer (768 shared + 256 king-bucketed neurons per side);
  - a pawn-structure lane (passed, isolated, doubled, backward and connected pawns, open files), cached by pawn key;
  - a king-pawn lane (each king's pawn shelter, pawn storms and open king files; passed pawns racing the enemy king
    and escorted by their own king), cached by pawns and king squares;
  - 32 output buckets by piece count and pawn formation, and no hidden layers, so it is about as fast as 5.1's network.
It was trained on 1.27 billion positions: 270M positions labelled by my own engines and 1.0 billion positions from
rated Lichess games evaluated by Stockfish (Lichess fishnet-evals, CC0).
Strength at 8+0.08: +21.0 +- 10.8 Elo against NARC Genesys 5.1 (SPRT, 1,124 games) and about 3628 +- 13 on the
CCRL Blitz scale (gauntlet against nine CCRL-rated engines, 1,008 games; 5.1 rated 3608 the same way).

Which executable?
  NARC-Singularity-@VERSION@-avx512.exe   CPUs with AVX-512 (Intel Ice Lake / Rocket Lake and newer server or
                                      workstation chips, AMD Zen 4 and newer).
  NARC-Singularity-@VERSION@-bmi2.exe     CPUs with AVX2 and fast BMI2 (Intel Haswell 2013 or newer, AMD Zen 3 or
                                      newer). The best choice for most computers.
  NARC-Singularity-@VERSION@-avx2.exe     AVX2 without fast BMI2: AMD Zen 1 / Zen 2 (Ryzen 1000-3000).
  NARC-Singularity-@VERSION@-sse42.exe    older x86-64 CPUs with SSE4.2 + POPCNT (Intel Nehalem 2008 or newer).
  NARC-Singularity-@VERSION@-generic.exe  any x86-64 CPU. Slowest; use it if no other build starts.
If unsure, try bmi2 first; if it closes at once or the GUI reports an error, go down the list.

The NNUE network (7.8 MB) is embedded in each executable; no other files are needed.
NARC Singularity has no GUI of its own: add it to a UCI chess GUI such as Arena, Cute Chess, Banksia or En Croissant.
The .bmp next to each executable is its logo for Arena; the banner, emblem and icon are in logo\, and the icon
is embedded in each .exe. Arena keeps an engine's country in its own engine list: after installing the engine,
set Engines > Manage > Details > Country to "Sri Lanka" for the flag.

UCI options
  Hash            transposition table size in MB (default 256; bench always uses 16)
  Threads         search threads (default 1; more threads use Lazy SMP)
  Move Overhead   milliseconds kept back per move for GUI or network delay (default 10)
  EvalFile        <embedded> (default) or the path of another .nnue network in the same format
  SyzygyPath      folder(s) with Syzygy tablebase files (.rtbw/.rtbz), ";"-separated (default <empty> = none)
  SyzygyProbeLimit  probe only positions with at most this many pieces (default 7)
  SyzygyProbeDepth  minimum depth for probing at the largest piece count (default 1)

Command line
  NARC-Singularity-@VERSION@-bmi2.exe bench [depth]    fixed-depth benchmark (signature: @BENCH@ nodes at depth 12)
  NARC-Singularity-@VERSION@-bmi2.exe perftsuite       move generation self-test on 7 reference positions

Training data credits: Lichess (database.lichess.org; Lichess/fishnet-evals on Hugging Face, CC0) for the
positions and Stockfish evaluations of 1.0B training positions. The Syzygy probing code is Fathom (MIT licence).

Author:  Madushan Dissanayake
Country: Sri Lanka
