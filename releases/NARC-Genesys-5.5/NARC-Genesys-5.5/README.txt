NARC Genesys 5.5
UCI chess engine written in C++ by Madushan Dissanayake, Sri Lanka.
The fifth generation of the NARC engines (previous releases: NARC Genesys 5.2, 5.1 and 5.0; before them, NARC NEXT 4.1).
Version 5.5: the 5.2 engine (long-time-control fixes, Syzygy support) with a new network, Pawn-Lane (DRNNUE07).
  - a Twin-Lane first layer;
  - a pawn-structure lane, cached by pawn key;
  - 32 output buckets by piece count and pawn formation;
  - no hidden layers, so it is faster than 5.2's TLH network.
It was trained on 270M positions, every label from my own engines.
Results at 8+0.08:
  - +11.5 +- 10.0 Elo against NARC Genesys 5.1 (SPRT, 1,396 games);
  - +17.2 +- 11.8 against the threat-input TLH network (SPRT, 932 games);
  - about 3601 +- 10 on the CCRL Blitz scale (5.1: 3608, 5.2: 3604 in the same gauntlet).

Which executable?
  NARC-Genesys-5.5-avx512.exe   CPUs with AVX-512 (Intel Ice Lake / Rocket Lake and newer server or
                                      workstation chips, AMD Zen 4 and newer).
  NARC-Genesys-5.5-bmi2.exe     CPUs with AVX2 and fast BMI2 (Intel Haswell 2013 or newer, AMD Zen 3 or
                                      newer). The best choice for most computers.
  NARC-Genesys-5.5-avx2.exe     AVX2 without fast BMI2: AMD Zen 1 / Zen 2 (Ryzen 1000-3000).
  NARC-Genesys-5.5-sse42.exe    older x86-64 CPUs with SSE4.2 + POPCNT (Intel Nehalem 2008 or newer).
  NARC-Genesys-5.5-generic.exe  any x86-64 CPU. Slowest; use it if no other build starts.
If unsure, try bmi2 first; if it closes at once or the GUI reports an error, go down the list.

The NNUE network is embedded in each executable; no other files are needed. The network (7.7 MB) is a third of
the size of 5.1's (25 MB), so it depends less on the CPU cache.
NARC Genesys has no GUI of its own: add it to a UCI chess GUI such as Arena, Cute Chess, Banksia or En Croissant.
The .bmp next to each executable is its logo for Arena; the banner and icon are in logo\, and the icon is
embedded in each .exe.

UCI options
  Hash            transposition table size in MB (default 256; bench always uses 16)
  Threads         search threads (default 1; more threads use Lazy SMP)
  Move Overhead   milliseconds kept back per move for GUI or network delay (default 10)
  EvalFile        <embedded> (default) or the path of another .nnue network in the same format
  SyzygyPath      folder(s) with Syzygy tablebase files (.rtbw/.rtbz), ";"-separated (default <empty> = none)
  SyzygyProbeLimit  probe only positions with at most this many pieces (default 7)
  SyzygyProbeDepth  minimum depth for probing at the largest piece count (default 1)

Command line
  NARC-Genesys-5.5-bmi2.exe bench [depth]    fixed-depth benchmark (signature: 1241892 nodes at depth 12)
  NARC-Genesys-5.5-bmi2.exe perftsuite       move generation self-test on 7 reference positions

Author:  Madushan Dissanayake
Country: Sri Lanka
