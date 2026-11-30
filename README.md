# Future
Personal, non-commercial desktop companion app for League of Legends (Electron + TypeScript/React). Built for my own use only — not distributed.

## What it does
- Suggests runes and item builds that fit the champion I'm playing, adapted to the enemy team composition.
- Updates item recommendations in real time based on enemy items (via the local Live Client Data API — only info already visible in-game).
- Post-game review of my own matches (KDA, CS/min, builds, win rate per champion).

## Riot APIs used
ACCOUNT-V1, SUMMONER-V4, MATCH-V5, LEAGUE-V4, SPECTATOR-V5, CHAMPION-MASTERY-V4 — only for my own account (CI3l0#BR2, BR1), at very low request volume.

## Notes
- No gameplay automation, no memory reading, no interaction with Vanguard.
- API key stored locally, never committed.

*Future isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc.*
