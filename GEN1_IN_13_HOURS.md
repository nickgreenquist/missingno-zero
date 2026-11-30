# Reaching #1 on Pokemon Showdown's Gen 1 Random ladder with a laptop and 13 hours of training

Back in September 2026, I built a bot (R8) that reached #1 on Pokemon Showdown's Gen 1 Random Battle ladder. It was trained on my MacBook Pro (M4 Pro), but the final net was the end of a 3-generation chain of runs bootstrapping off each other.

I wanted to actually know **"how long would it take to train a #1-caliber bot from scratch on my Mac, from start to finish."**

Using a small net called G1L (~4x smaller than my September R8 bot), I was able to reach #1 with **13.4 hours** of training at **6.35 million games** (pure self-play from random weights).

<figure align="center">
  <img src="media/board_gen1_13h.png" width="42%" alt="">
  <figcaption><em><b>#1</b> on 2026-11-27 · Elo 1647 · 117-57 · <a href="https://web.archive.org/web/20261127231338/https://pokemonshowdown.com/ladder/gen1randombattle.json?includebots&snap=1795821218">archived at #1</a></em></figcaption>
</figure>

## Compared with the September bot

| | R8 (September) | G1L (November) |
|---|---|---|
| Start | 3-generation chain | random weights |
| Size | 3.1M parameters | 0.8M parameters |
| Throughput | ~18 games/s | ~130 games/s (~7x faster) |
| Training | 70-120h on the same laptop* | 13.4h (6.35M games) |
| Ladder | #1 on 2026-09-29 | #1 on 2026-11-27 |

\* R8 trained on my laptop when other stuff was running, so I can only give a range: the estimate is anywhere between 70h and 120h of total training time.

## Offline evaluations

Games between G1L and R8 along with a common opponent on a local server:

| Matchup | Result |
|---|---|
| G1L policy vs. R8 policy | **53.1%** for G1L |
| With search on both sides (as on the ladder) | **50.4%** |
| Against [Foul Play](https://github.com/pmariglia/foul-play) (benchmark bot) | **~72%** each |

## Details

| | |
|---|---|
| Laptop | MacBook Pro, M4 Pro (14-core CPU, 20-core GPU), 24 GB |
| Model | 0.8M parameter transformer model (64d x 4 layers x 4 heads) |
| Simulator | [pkmn/engine](https://github.com/pkmn/engine) wrapped in Rust, running hundreds of battles at once with the net on the Mac's GPU |
| Throughput | ~130 games/s (6.35 million games in 13.4 hours) |
| Training | PPO self-play against a pool of its own past versions |
| Ladder play | Shallow search on the laptop's CPU |

## FAQ

- **How many games/s did G1L train at?** About **130 games/s**, which is **7x faster** than my September run (~18 games/s).
- **Any fun trick in training?** Mostly using as small a net as possible (0.8M vs. 3.1M parameters) and adding small tricks together to get ~7x faster games/s than September.
- **Did G1L play mostly humans or bots?** On the way up it played a lot of humans. It played mostly bots near the top. Probably because most top-rated human players don't opt in to play bots.
- **Does G1L use play-time search?** Yes, but shallow. I tried a deeper search like my gen 9 bot uses, but it didn't help.
- **How many sims in search?** 512 sims total, split across 4 sampled guesses of the opponent's hidden sets (~0.3s per turn on CPU).
- **Can I get more details?** DM me on Discord: MissingNoZero.

---

<sub>This is a personal project. Opinions, code, and views are solely my own and not my employer's.</sub>
