# Economy

Numbers that run the game economy, from the `configuration`, `rarityData` and related files.

## <img src="images/stats/stats.png" width="30"> Player XP and levels

- XP per win: 600
- Max level XP: 534,000
- Level XP growth: 0.75 (each level needs more XP than the last)

## <img src="images/currency/pet.png" width="30"> Pet XP

- Pet XP per match: 600
- Pet XP per roll: 400
- Max pet XP: 45,000
- Pet level growth: 0.85

So pets level up both by playing matches and by rolling blocks.

## <img src="images/stats/time.png" width="30"> AFK

- Reward timer: 120 seconds
- AFK threshold: 900 seconds

## <img src="images/stats/head.png" width="30"> Invites

- Reward per invited friend: 50
- Invite popup interval: 480 seconds

## Rarities

The game has these rarity levels, in order:

1. Common
2. Uncommon
3. Rare
4. Epic
5. Legendary
6. Mythic

Each one has its own color in the game files. Note: the main `rarityData` file lists five (Common, Rare, Epic, Legendary, Mythic), but "Uncommon" also appears on chairs, so there are six in practice.

## Auras and boosts

The game has an aura/effect system. Auras are the visual glows, and effects are what they do. The ones in the files:

- **Effects:** Shield (block damage), PetDisabled (enemy pet turned off), Celebration (Fireworks payoff), CashReward, TimeModifier and TimerRate (clock speed), FrostyAura.
- **Boost multipliers:** CashMult, StreakMult, WinMult, XpMult. These multiply what you earn, and come from potions, VIP, or game passes.

## Currencies

The game uses a few currencies:

- <img src="images/currency/cash.png" width="24"> **Cash**: the main currency, used to open most blocks.
- <img src="images/currency/specialkey.png" width="24"> **Special Key**: used for the Secret Block, bought with Robux.
- <img src="images/currency/coin.png" width="24"> **Coin** and others appear in the icon data.

## <img src="images/currency/vip.png" width="30"> Paid items

There are developer products (direct Robux purchases) for boosts, revives, streaks, cash, chairs, a battle pass, and a steal product. There is also a VIP subscription. The exact Robux prices are set on the Roblox store page, not in these files, so they are not listed here.

<img src="images/currency/potion.png" width="40" title="Potion"> <img src="images/currency/chair.png" width="40" title="Chair"> <img src="images/currency/frozentime.png" width="40" title="Frozen Time"> <img src="images/currency/vip.png" width="40" title="VIP">

## A note on the build

The game's config is marked `DataVersion = "TEST_13"` and `TEST_MODE = "NORMAL"`, which suggests this data came from a test or beta build of the game. Some numbers may differ from the live version.

## All icons

Every icon pulled from the game, for reference.

Currency and items:

<img src="images/currency/cash.png" width="56" title="Cash"> <img src="images/currency/coin.png" width="56" title="Coin"> <img src="images/currency/specialkey.png" width="56" title="Special Key"> <img src="images/currency/potion.png" width="56" title="Potion"> <img src="images/currency/chair.png" width="56" title="Chair"> <img src="images/currency/vip.png" width="56" title="VIP"> <img src="images/currency/pet.png" width="56" title="Pet"> <img src="images/currency/frozentime.png" width="56" title="Frozen Time">

Stats and UI:

<img src="images/stats/wins.png" width="56" title="Wins"> <img src="images/stats/streak.png" width="56" title="Streak"> <img src="images/stats/stats.png" width="56" title="Stats"> <img src="images/stats/tasks.png" width="56" title="Tasks"> <img src="images/stats/time.png" width="56" title="Time"> <img src="images/stats/head.png" width="56" title="Head"> <img src="images/stats/flag.png" width="56" title="Flag"> <img src="images/stats/settings.png" width="56" title="Settings">
