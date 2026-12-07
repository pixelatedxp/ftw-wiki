# ftw-wiki

Notes on how the Roblox game **Finish The Words** works under the hood: pets, blocks (eggs), drop rates, the ranked system, word categories, and the game economy.

Everything here was pulled from the game's own client-side config, read-only. No private data, no exploits. Numbers are copied straight from the game files, so they are the real values the game uses, not guesses. Where something could not be read or is uncertain, it says so.

## Contents

- [Pets](docs/pets.md) — every pet, its rarity, price, ability, and which block it comes from
- [Blocks (eggs)](docs/blocks.md) — each block, its cost, and exact drop rates
- [Modes](docs/modes.md) — 2/4/6 player matches and unreleased modes
- [Ranked](docs/ranked.md) — rank thresholds, how much rating you win or lose, placements
- [Daily quests & AFK](docs/quests.md) — all daily quests and the AFK reward table
- [Free rewards](docs/free-rewards.md) — login streak, playtime, and group rewards (free chairs)
- [Cosmetics](docs/cosmetics.md) — chairs, skins, and titles
- [Categories](docs/categories.md) — how the game picks words, and the 5 difficulty tiers
- [Season](docs/season.md) — the season reward track and what a reset does
- [Economy](docs/economy.md) — XP, cash, pet leveling, AFK, invites, rarities, auras

## Quick facts

- There are **36 pets** across 5 blocks, plus a few not sold in blocks.
- There are **5 blocks**: Starter, Rare, Summer, Furry, and a Robux-only Secret block.
- Ranks go Unranked, Bronze, Silver, Gold, Diamond, Platinum, **Pro**. Pro starts at 2000 rating and has no cap.
- Words are chosen by **category** (like Animal or Food), across 5 difficulty tiers.
- The game uses a **Glicko-2** rating system, the same family used by Chess.com.
