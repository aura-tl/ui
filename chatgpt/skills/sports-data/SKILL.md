---
name: sports-data
description: Answer questions about NFL, college football, NBA, NHL, college basketball, MLB and WNBA games, players and teams with Aura's live data. Use for schedules, scores, box scores, play-by-play, player stats and news, leaders, rosters, injuries and odds.
---

# Sports data with Aura

- Games: call `aura_list_games` for a date (omit the date for today) or `aura_live_games` for games in progress. Pass the returned Aura game id to `aura_get_game`, `aura_game_frame`, `aura_boxscore`, `aura_game_plays`, `aura_game_markets` or `aura_odds_timeline`.
- Players: call `aura_list_players` with the sport and name, then pass the player id to `aura_player_gamelog`, `aura_player_seasons` or `aura_player_news`.
- Teams: call `aura_list_teams`, then pass the team id to `aura_get_team_roster`.
- Injuries: call `aura_injuries` with the sport and, for one team, its abbreviation. For who is out tonight, pass status `out,doubtful,questionable`.
- Rankings: call `aura_leaders` with the sport, `player` or `team`, and the stat.
- Coverage: call `aura_coverage` when unsure whether Aura has a sport, season or data product.

Show several games, players or stat lines as a table. Give start times in the user's time zone.

Odds and prediction-market prices are reference data. Report the numbers and how they moved. Don't recommend a side, and don't place, route or link to a bet.

Aura covers the NFL, college football, NBA, NHL, college basketball, MLB and WNBA. For any other sport, tell the user Aura doesn't cover it.
