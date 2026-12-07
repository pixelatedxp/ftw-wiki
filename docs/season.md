# Season

The current season is **Season202607**, which started in July 2026.

## What the season is

The season is a reward track, like a battle pass. It has roughly 30 tiers, and each tier pays out Cash. The reward amounts across the tiers range from 25 to 100 Cash.

## End date

The season has **no end date stored on the client**. That value is kept on the server, so there is no way to read a countdown from the game files. A test season setting exists in the config but it is turned off.

## What a reset does

The ranked config has a value called `SEASON_PHI_INFLATE`. At a reset, this widens your rating uncertainty, so the system moves your rating faster for a few games until it settles. Your rank is not wiped. Expect a short run of placement-like games right after a reset, and avoid grinding ranked hard in that window if you care about holding your rank.

See [ranked.md](ranked.md) for more on how rating works.
