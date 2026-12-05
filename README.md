<div align="center">

<img src="assets/logo.png" alt="NARC Engine logo" width="1613" height="978">

# NARC Chess Engine 





### ♞ *Not All Real Computations* ♞

**An original chess engine ,  written from scratch, with a  neural
network trained from Zero knowledge using a carefully curated small high quality dataset.**

![Version: 6.1](https://img.shields.io/badge/version-6.1-blue.svg)
![CCRL Rating : 3323](https://img.shields.io/badge/CCRL%20perf%20rating-3323-gold.svg)
![Protocol: UCI](https://img.shields.io/badge/protocol-UCI-success.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows%20x64-0078D6.svg)




</div>

---

## About

NARC is an original UCI chess engine built entirely from scratch. Aim of this project is to use AI powered 
R & D process to find the limits of chess engine development. AI was a helpful tool that helped the engine to
cross  3300,  but since then, the strength came as a result of my own experimentations. 
No borrowed code, and no borrowed network. The trainer and the Neural network architecture 
also my own. NARC engine also prioratize the data efficiency, and the lastest version managed to 
score positively against engines that contains NNUEs trained on ten time more data. 


## Versions

1. The version 4.1 (NARC NEXT version) :-   Has a rating of 3323 according to the  CCRL 40/15 list. 
2. The version 5.1 (NARC Genesys version ):-  Has a provisional rating of 3402 and it is stil being tested by CCRL
3. The version 5.5 (NARC Genesys without bugs) :- This is the bug fixed version of 5.1, it has the same strength as 5.1 in STC but 
4. about 100 points stronger in very long time controls (Specially in slow blitz and Rapid). This is due to the fact that earlier 5.1 
5. version judges the completely drawn endgames incorrectly and blunders the game away. 
6. The version 6.1 (NARC Singularity 6.1):-  This is the current strongest version, Not yet tested. 


## Engine originality and dataset (Version 6.1) 

- **Code** :- Original engine created from sratch with the help of AI assistance. 
- **NNUE** :- Trained from sratch starting from random weights (zero knowledge), using my own trainer and a NNUE architecture that I came up with. 
  **Dataset** :- Custom 1.2B dataset. 
   It contains 
    1. Engines own Selfplay games ( HCE version upto NARC Genesys)  
    2. Positions from Engine games, which were relabelled by previous versions of NARC engine
    3. Positions labelled by CeylonDemon engine and its development versions.
    4. LIchess game positions (Human games), they were relabelled by NARC Engine.
    5. Lichess game positions (Human games) which were annotated by stockfish. 
    (This portion of the dataset was only rescaled by NARC engine, leaving stockfish annotations as it is  ) 



## Download & use

1. Download **`NARC-Engine.exe`** from this repository (or the Releases page).
2. In your UCI chess GUI (Arena, Cute Chess, BanksiaGUI, ChessBase, …):
   **Install New Engine → select `NARC-Engine.exe` → protocol UCI.**
3. For full strength, set the **`Threads`** option to your CPU core count.

### UCI options

| Option        | Default   | Meaning                                   |
|---------------|-----------|-------------------------------------------|
| Threads       | 1         | Search threads — set to your core count   |
| Hash          | 256       | Transposition table size (MB)             |


## NNUE Architecture

I tested over 20 different NNUE architectures since the start of this project.
I came up with the following architecture incrementally as a result of patching 
the weaknesses of each version of the engine.

One of the main objectives of this project is to find the most efficient 
NNUE architecture for a limited dataset and the following is the best one so
far (which works with dataset composition created for this project). 

The effectiveness of the architecture directly linked to the dataset composition
so, it is unsure about the effectiveness of this architecture on other dataset 
compositions. 

|
<img src="assets/Sentinel_arch.png" alt="NARC Engine logo" width="854" height="775">


## License

NARC Series of Engines are free software under the GNU General Public License v3 or later. See See [LICENSE](LICENSE).

## Credits

- Engine design,implementation, Testing and neural network design: **Madushan Dissanayake**.
  Coding help :- CLaude 
- Piece-square table values: the public **PeSTO** tables by **Ronald Friederich**
  (RofChade).
