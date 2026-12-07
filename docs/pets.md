# Pets

Every pet in the game, with its in-game name, rarity, direct buy price, ability, and the block it drops from. Images load from Roblox using each pet's asset ID.

A pet's **Rarity** is the tag the game gives it. Its **drop rate** is a separate number, set per block (see [Blocks](blocks.md)). The two do not always match. For example Demon Imp is tagged Epic but drops 51 percent of the time in its block.

Direct price is the number the game stores for buying a pet directly. These look like Robux prices to skip rolling, but the game files do not label the currency, so treat them as a rough guide.

## Full list

| Image | Pet | Rarity | Direct price | Ability | From block |
|-------|-----|--------|--------------|---------|------------|
| <img src="images/alien.png" width="48"> | Extraterrestrial (Alien) | Legendary | 7 | Extend | Secret (13%) |
| <img src="images/axolotl.png" width="48"> | Axolotl Queen | Rare | 700 | Regenerate | Starter (13%) |
| <img src="images/beach.png" width="48"> | Beach | Rare | 285 | Lifeguard / Streak | Not in a block |
| <img src="images/bee.png" width="48"> | Bumblebee | Rare | 8500 | Sting / Swarm | Starter (1%) |
| <img src="images/bluecat.png" width="48"> | Azure Flame Kitune (BlueCat) | Mythic | 170 | Extra Life | Not in a block |
| <img src="images/bomb.png" width="48"> | Bomb | Mythic | 42500 | Match / Explosion | Summer (0.5%) |
| <img src="images/books.png" width="48"> | Pile Of Dictionaries (Books) | Common | 266 | Hint | Starter (31%) |
| <img src="images/bunny.png" width="48"> | Bunny | Rare | 699 | Open Egg / Egg Reward | Rare (31%) |
| <img src="images/catemoji.png" width="48"> | Knitten (CatEmoji) | Rare | 685 | Mute | Furry (31%) |
| <img src="images/chip.png" width="48"> | Chip | Epic | 1635 | Chip / Time Cut | Furry (13%) |
| <img src="images/clock.png" width="48"> | Clock | Rare | 685 | Clockwork | Summer (31%) |
| <img src="images/easterfairy.png" width="48"> | Easter Fairy | Legendary | 42500 | Easter Hunt / Reward | Furry (0.5%) |
| <img src="images/eraser.png" width="48"> | Eraser | Common | 170 | Save (erase a strike) | Starter (50%) |
| <img src="images/fireworks.png" width="48"> | Fireworks | Mythic | 21250 | Spark / Force Prefix | Summer (1%) |
| <img src="images/frosty.png" width="48"> | Frosty | Epic | 17000 | Frosty | Starter (0.5%) |
| <img src="images/glacielle.png" width="48"> | Glacielle | Epic | 21 | Blizzard / Ice / Thaw | Secret (4%) |
| <img src="images/glitch.png" width="48"> | Glitch | Legendary | 85 | Glitch | Secret (1%) |
| <img src="images/goobat.png" width="48"> | Goobat | Rare | 1889 | Slime | Starter (4.5%) |
| <img src="images/heartdragon.png" width="48"> | Heart Dragon | Epic | 4799 | Shield (Love) | Rare (4.5%) |
| <img src="images/hydra.png" width="48"> | Hydra | Epic | 1599 | Duplicate | Rare (13%) |
| <img src="images/imp.png" width="48"> | Demon Imp | Epic | 2 | Wither | Secret (51%) |
| <img src="images/lily.png" width="48"> | Lily | Legendary | 49999 | Grow Leaf / Bloom | Rare (0.5%) |
| <img src="images/lumi.png" width="48"> | Lumi | Legendary | 21250 | Moon Phases / Recover HP | Furry (1%) |
| <img src="images/neoncat.png" width="48"> | NeonCat | Rare | 1889 | Charge / Skip | Not in a block |
| <img src="images/rich.png" width="48"> | Moneybags (Rich) | Legendary | 19 | Greed (+10% cash) | Not in a block |
| <img src="images/rime.png" width="48"> | Rime | Epic | 4722 | Shadow / Pressure | Furry (4.5%) |
| <img src="images/robokid.png" width="48"> | RoboKid | Rare | 1889 | Charge / Skip | Not in a block |
| <img src="images/robot.png" width="48"> | Robot | Epic | 3 | Processing (+2s) | Secret (31%) |
| <img src="images/sandcastle.png" width="48"> | Sand Castle | Legendary | 4722 | Fortify / Sand Defense | Summer (4.5%) |
| <img src="images/scoob.png" width="48"> | Scoob | Rare | 425 | Rescue (recover 4th strike) | Furry (50%) |
| <img src="images/seagull.png" width="48"> | Seagull | Epic | 1635 | Seagull / Foul Play | Summer (13%) |
| <img src="images/shark.png" width="48"> | Shark | Rare | 399 | Blood Frenzy | Rare (50%) |
| <img src="images/sherbet.png" width="48"> | Sherbet | Rare | 1889 | Charge / Skip | Not in a block |
| <img src="images/soccerball.png" width="48"> | Soccer Ball | Rare | 425 | Score | Summer (50%) |
| <img src="images/void.png" width="48"> | IX (Void) | Legendary | 20999 | Void (negate ability) | Rare (1%) |
| <img src="images/volcat.png" width="48"> | Volcat | Rare | 1889 | Charge / Skip | Not in a block |

## Abilities explained

These are the pets whose ability text is readable in the game files. For the rest, only the ability name is known, shown above.

**Attacking and disruption**
- **Extend** (Alien): every 3 rounds, adds a letter to the prefix, making words harder.
- **Duplicate** (Hydra): every 5 turns, forces the full word to be typed.
- **Glitch** (Glitch): every 5 turns, scrambles the opponent's prefix.
- **Void** (Void): negates an ability. Good against Alien, Hydra and Glitch.
- **Chip** (Chip): repeat a 2-letter suffix 3 times and the enemy loses 3 seconds.
- **Score** (Soccer Ball): every 3 rotations, after the opponent gets a strike, steal 3 seconds.
- **Foul Play** (Seagull): answer in under 2 seconds to build stacks, then raise the enemy pet's cooldowns by 2.
- **Mute** (Knitten and Glacielle): at 2 to 3 stacks, disables the enemy pet for 3 turns. Shutting off the enemy pet is one of the strongest effects in the game.
- **Wither** (Imp): deals damage to the opponent. Seen in match logs as an attack.

**Defending**
- **Love / Shield** (Heart Dragon): every 3 turns, block damage.
- **Lifeguard** (Beach): answer 5 words in a row with no mistakes to gain a shield, once per game.
- **Fortify / Sand Defense** (Sand Castle): gain sand for each correct word, lose sand on a strike, and at 45 sand gain a shield.
- **Ice / Thaw** (Glacielle): collect icicles, lose one per strike.

**Healing**
- **Bloom** (Lily): heals a life. Seen in match logs.
- **Regenerate** (Axolotl): heals.

**Time and utility**
- **Clockwork** (Clock): answer in under 5 seconds to gain 2 seconds next turn.
- **Processing** (Robot): gain 2 seconds on the clock.
- **Shadow / Pressure** (Rime): words ending in -x, -ly, -ing or -mn build stacks, and at 3 stacks you steal 6 seconds.
- **Hint** (Books): every 10 rounds, reveal a hint.
- **Greed** (Moneybags): plus 10 percent cash from wins, no combat effect.
- **Save** (Eraser): every other round, erase a strike.
- **Rescue** (Scoob): up to every 3 turns, recover your 4th strike.

## Best pets

The strongest effect is disabling the enemy pet, because it turns off whatever they rely on.

- **Knitten** and **Glacielle** both Mute the enemy pet for 3 turns. Top picks.
- **Void** negates an ability outright.
- **Hydra** and **Alien** make rounds harder for the opponent.
- **Rime** and **Seagull** are the two that most punish a fast or suffix-heavy player.

## Notes

- Six pets are not sold in any block: Beach, Azure Flame Kitune, NeonCat, Moneybags, RoboKid, Sherbet, and Volcat. They likely come from the shop, limited events, or direct purchase.
- Charge and Skip appear on four pets (NeonCat, RoboKid, Sherbet, Volcat), which all share the same two abilities, so they are effectively reskins of each other.
- Pet icons use the asset IDs listed in [data notes](#asset-ids) below.

## Asset IDs

Each pet image above comes from these Roblox asset IDs, in case a link breaks:

Alien 82469462967470, Axolotl 70954821585769, Beach 94225260568567, Bee 97580717741833, BlueCat 121868650261876, Bomb 96057784946718, Books 87652358943425, Bunny 113092843362849, CatEmoji 80474704054688, Chip 129559022948849, Clock 74464731170659, EasterFairy 71175295905301, Eraser 87439936619757, Fireworks 114915969963106, Frosty 111527321927719, Glacielle 80474704054688, Glitch 94225260568567, Goobat 95843171265007, HeartDragon 95169327189070, Hydra 102079004265881, Imp 90522996846143, Lily 131725693935004, Lumi 115411645878494, NeonCat 80654917210040, Rich 70380217066624, Rime 117519104104634, RoboKid 91774232781121, Robot 107931926539430, SandCastle 139154206168501, Scoob 110456096154626, Seagull 107492569424835, Shark 139616706249560, Sherbet 91473182942235, SoccerBall 110462999209272, Void 75151205109746, Volcat 118869064320553.

## Image gallery

These load from Roblox's thumbnail service. If an image does not show, the asset ID above still points to it. GitHub sometimes blocks these, in which case open the asset ID link directly on roblox.com.

<img src="images/alien.png" width="80" title="Extraterrestrial"> Extraterrestrial  
<img src="images/axolotl.png" width="80" title="Axolotl Queen"> Axolotl Queen  
<img src="images/beach.png" width="80" title="Beach"> Beach  
<img src="images/bee.png" width="80" title="Bumblebee"> Bumblebee  
<img src="images/bluecat.png" width="80" title="Azure Flame Kitune"> Azure Flame Kitune  
<img src="images/bomb.png" width="80" title="Bomb"> Bomb  
<img src="images/books.png" width="80" title="Pile Of Dictionaries"> Pile Of Dictionaries  
<img src="images/bunny.png" width="80" title="Bunny"> Bunny  
<img src="images/catemoji.png" width="80" title="Knitten"> Knitten  
<img src="images/chip.png" width="80" title="Chip"> Chip  
<img src="images/clock.png" width="80" title="Clock"> Clock  
<img src="images/easterfairy.png" width="80" title="Easter Fairy"> Easter Fairy  
<img src="images/eraser.png" width="80" title="Save"> Save  
<img src="images/fireworks.png" width="80" title="Fireworks"> Fireworks  
<img src="images/frosty.png" width="80" title="Frosty"> Frosty  
<img src="images/glacielle.png" width="80" title="Glacielle"> Glacielle  
<img src="images/glitch.png" width="80" title="Glitch"> Glitch  
<img src="images/goobat.png" width="80" title="Goobat"> Goobat  
<img src="images/heartdragon.png" width="80" title="Heart Dragon"> Heart Dragon  
<img src="images/hydra.png" width="80" title="Hydra"> Hydra  
<img src="images/imp.png" width="80" title="Demon Imp"> Demon Imp  
<img src="images/lily.png" width="80" title="Lily"> Lily  
<img src="images/lumi.png" width="80" title="Lumi"> Lumi  
<img src="images/neoncat.png" width="80" title="NeonCat"> NeonCat  
<img src="images/rich.png" width="80" title="Moneybags"> Moneybags  
<img src="images/rime.png" width="80" title="Rime"> Rime  
<img src="images/robokid.png" width="80" title="RoboKid"> RoboKid  
<img src="images/robot.png" width="80" title="Robot"> Robot  
<img src="images/sandcastle.png" width="80" title="Sand Castle"> Sand Castle  
<img src="images/scoob.png" width="80" title="Rescue"> Rescue  
<img src="images/seagull.png" width="80" title="Seagull"> Seagull  
<img src="images/shark.png" width="80" title="Shark"> Shark  
<img src="images/sherbet.png" width="80" title="Sherbet"> Sherbet  
<img src="images/soccerball.png" width="80" title="Soccer Ball"> Soccer Ball  
<img src="images/void.png" width="80" title="IX"> IX  
<img src="images/volcat.png" width="80" title="Volcat"> Volcat  
