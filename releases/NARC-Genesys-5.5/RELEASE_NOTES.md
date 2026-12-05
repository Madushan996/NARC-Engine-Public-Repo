# NARC Genesys 5.5

UCI chess engine by Madushan Dissanayake (Sri Lanka). 5.5 combines the long-time-control search fixes of 5.2 with a
new NNUE architecture, **Pawn-Lane**, trained only on positions labelled by my own engines.

## What's new compared with 5.1

### Search
- **Correction history fixed:** in long games 5.1 could lock its evaluation at 0.00 in endgames it was losing.
  5.5 no longer learns corrections from draw scores, caps each correction at 1.28 pawns (5.1: about 4 pawns) and
  lets old corrections fade after every move.
- **Threefold repetition** is counted with the real game history, not only the current search line.
- **Null-move verification:** deep null-move cutoffs are verified, which guards against zugzwang mistakes.
- **Syzygy endgame tablebases:** UCI option `SyzygyPath` (probing code: Fathom, MIT licence).

### Network: Pawn-Lane (format DRNNUE07)
- **Twin-Lane first layer:** 768 neurons shared by every king position + 256 neurons for 16 king buckets, per side
  (3.7M weights; 5.1: 12.6M).
- **Pawn lane (64 neurons):** passed, isolated, doubled, backward and connected pawns, and open files; computed once
  per pawn structure and cached, so it is almost free during search.
- **32 output buckets** by piece count and pawn formation (closed, semi-closed, open, very open).
- **No hidden layers:** about as fast as 5.1's network.
- **Training data:** 270M positions, every label from my own engines (self-play, and engine and human games
  relabelled by NARC). Trained from random weights until the validation loss stopped improving (16 epochs).

### Other
- **Default `Hash` is 256 MB** (5.1: 16 MB), better for long time controls when the GUI does not set it.
  `bench` always uses 16 MB, so its signature stays comparable.

## Strength (8+0.08, one thread)
| Test | Result |
|---|---|
| Against NARC Genesys 5.1 (SPRT, 1,396 games) | **+11.5 ± 10.0 Elo** |
| Gauntlet against nine CCRL-rated engines | **3601 ± 10** CCRL Blitz (5.1: 3608 ± 9) |

At short time controls 5.5 is about as strong as 5.1; the search fixes target long games, where 5.1 misjudged
drawn endgames. Strength at long time controls has not been measured yet.

## Downloads
| File | For |
|---|---|
| `NARC-Genesys-5.5-bmi2.exe` | most computers (Intel Haswell 2013+, AMD Zen 3+): **try this first** |
| `NARC-Genesys-5.5-avx512.exe` | CPUs with AVX-512 (Intel Ice Lake+, AMD Zen 4+) |
| `NARC-Genesys-5.5-avx2.exe` | AMD Zen 1 / Zen 2 (Ryzen 1000–3000) |
| `NARC-Genesys-5.5-sse42.exe` | older x86-64 CPUs |
| `NARC-Genesys-5.5-generic.exe` | any x86-64 CPU (slowest) |

The network is embedded in each executable. Bench signature: `bench 12` = **1,241,892 nodes**.
SHA-256 checksums: `NARC-Genesys-5.5.sha256`.

## Credits
- Syzygy probing: [Fathom](https://github.com/jdart1/Fathom) (MIT licence; Ronald de Man, basil00, Jon Dart).
- The transposition-table replacement scheme and the static exchange evaluation follow Stockfish's design
  (re-implemented; no Stockfish code or network).
