# Ranked

How the ranked system works, taken from the game's `rankedConstants` and `rankData` files.

## Ranks

Rating decides your rank. The brackets are:

| Badge | Rank | Rating range |
|-------|------|--------------|
| <img src="images/ranks/unranked.png" width="40"> | Unranked | no games played |
| <img src="images/ranks/bronze.png" width="40"> | Bronze | 0 to 1300 |
| <img src="images/ranks/silver.png" width="40"> | Silver | 1300 to 1500 |
| <img src="images/ranks/gold.png" width="40"> | Gold | 1500 to 1700 |
| <img src="images/ranks/diamond.png" width="40"> | Diamond | 1700 to 1850 |
| <img src="images/ranks/platinum.png" width="40"> | Platinum | 1850 to 2000 |
| <img src="images/ranks/pro.png" width="40"> | Pro | 2000 and up |

Pro has no upper limit, which is why it has no progress bar. Once you are at 2000 or above, you are Pro no matter how high you climb.

## Rating and LP

The game uses a **Glicko-2** rating system. Your visible rating is worked out from a hidden value with this formula:

```
rating = 173.7178 * Mu + 1500
```

Each win or loss moves your rating by an LP amount:

- Minimum change: 10
- Base change: 20
- Maximum change: 35

The exact amount scales with the rating gap between you and your opponent, using a scale factor of 200. In plain terms:

- Beat someone far below you and you gain close to the minimum. This is why beating low-rated players often shows plus 0 or plus 1.
- Beat someone above you and you gain close to the maximum, up to 35.
- The same works in reverse for losses.

## Placements

- You play **5 placement matches** when you start ranked.
- You need to be at least level 1 to play ranked.

## Match sizes

Ranked has three formats:

- 1v1 (2 players)
- 1v1v1v1 (4 players)
- A 6 player mode

Each format has its own separate rating, so your 1v1 rank and your 4-player rank are tracked apart from each other.

There is one region, Global.

## Season resets

The ranked files include a value called `SEASON_PHI_INFLATE`. In Glicko-2, that controls how much your rating uncertainty widens at a reset. In practice, when a season resets your rating becomes less certain for a few games, so the system moves you faster until it settles again. Your rank itself is not wiped, but expect a short stretch of placement-like games after a reset.

## Other ranked numbers

- Queue timeout: 300 seconds
- Ranked lobby timeout: 30 seconds
- Matchmaking runs on a 0.5 second interval with up to 20 workers
- Up to 50 matches can be created per cycle
