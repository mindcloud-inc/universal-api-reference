# <img src="https://images.mindcloud.co/apps/icons/college-football-data-icon_1775759081778.png" alt="College Football Data logo" width="28" height="28"> College Football Data: Universal API

Official College Football Data API for teams, games, rankings, recruiting, ratings, play-by-play, advanced metrics, and live college football data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/collegeFootballData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://collegefootballdata.com
- **Vendor API docs:** https://api.collegefootballdata.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/collegeFootballData/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (60)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/get-categories.md) | read | Retrieves team statistical categories from College Football Data. |
| [List Play Stat Types](actions/get-play-stat-types.md) | read | Retrieves play stat types from College Football Data. |
| [List Play Types](actions/get-play-types.md) | read | Retrieves play types from College Football Data. |

### Drives

| Action | Operation | Description |
| --- | --- | --- |
| [List Drives](actions/get-drives.md) | read | Retrieves historical drives from College Football Data. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Advanced Game Stats](actions/get-advanced-game-stats.md) | read | Retrieves advanced game statistics from College Football Data. |
| [List Game Havoc Stats](actions/get-game-havoc-stats.md) | read | Retrieves game havoc statistics from College Football Data. |
| [List Game Player Stats](actions/get-game-player-stats.md) | read | Retrieves player box score statistics from College Football Data. |
| [List Game Team Stats](actions/get-game-team-stats.md) | read | Retrieves team box score statistics from College Football Data. |
| [List Games](actions/get-games.md) | read | Retrieves historical games from College Football Data. |
| [Get Live Plays](actions/get-live-plays.md) | read | Retrieves live play-by-play data from College Football Data. |
| [List Media](actions/get-media.md) | read | Retrieves game media information from College Football Data. |
| [List Play Stats](actions/get-play-stats.md) | read | Retrieves player-play associations from College Football Data. |
| [List Plays](actions/get-plays.md) | read | Retrieves historical plays from College Football Data. |
| [List Predicted Points Added By Game](actions/get-predicted-points-added-by-game.md) | read | Retrieves team PPA metrics by game from College Football Data. |
| [List Scoreboard](actions/get-scoreboard.md) | read | Retrieves live scoreboard data from College Football Data. |
| [List Weather](actions/get-weather.md) | read | Retrieves game weather data from College Football Data. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Adjusted Player Passing Stats](actions/get-adjusted-player-passing-stats.md) | read | Retrieves opponent-adjusted player passing statistics from College Football Data. |
| [List Adjusted Player Rushing Stats](actions/get-adjusted-player-rushing-stats.md) | read | Retrieves opponent-adjusted player rushing statistics from College Football Data. |
| [List Conferences](actions/get-conferences.md) | read | Retrieves conferences from College Football Data. |
| [List Draft Picks](actions/get-draft-picks.md) | read | Retrieves historical NFL draft picks from College Football Data. |
| [List Kicker Paar](actions/get-kicker-paar.md) | read | Retrieves kicker PAAR ratings from College Football Data. |
| [List Player Season Stats](actions/get-player-season-stats.md) | read | Retrieves player season statistics from College Football Data. |
| [List Player Usage](actions/get-player-usage.md) | read | Retrieves player usage data from College Football Data. |
| [List Predicted Points Added By Player Game](actions/get-predicted-points-added-by-player-game.md) | read | Retrieves player PPA statistics by game from College Football Data. |
| [List Predicted Points Added By Player Season](actions/get-predicted-points-added-by-player-season.md) | read | Retrieves player PPA statistics by season from College Football Data. |
| [List Recruits](actions/get-recruits.md) | read | Retrieves player recruiting rankings from College Football Data. |
| [List Returning Production](actions/get-returning-production.md) | read | Retrieves returning production data from College Football Data. |
| [List Roster](actions/get-roster.md) | read | Retrieves historical team rosters from College Football Data. |
| [List Transfer Portal](actions/get-transfer-portal.md) | read | Retrieves transfer portal entries from College Football Data. |
| [Search Players](actions/search-players.md) | read | Finds players in College Football Data by name. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Venues](actions/get-venues.md) | read | Retrieves venues from College Football Data. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [List Field Goal Expected Points](actions/get-field-goal-expected-points.md) | read | Retrieves field goal expected points from College Football Data. |
| [List Predicted Points](actions/get-predicted-points.md) | read | Retrieves predicted points by down and distance from College Football Data. |
| [List Pregame Win Probabilities](actions/get-pregame-win-probabilities.md) | read | Retrieves pregame win probabilities from College Football Data. |
| [List Win Probability](actions/get-win-probability.md) | read | Retrieves play win probabilities from College Football Data. |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [List Draft Positions](actions/get-draft-positions.md) | read | Retrieves NFL draft position categories from College Football Data. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [List Lines](actions/get-lines.md) | read | Retrieves historical betting lines from College Football Data. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Advanced Box Score](actions/get-advanced-box-score.md) | read | Retrieves an advanced box score from College Football Data. |
| [List Aggregated Team Recruiting Ratings](actions/get-aggregated-team-recruiting-ratings.md) | read | Retrieves aggregated team recruiting ratings from College Football Data. |
| [List Conference S P](actions/get-conference-sp.md) | read | Retrieves conference SP+ data from College Football Data. |
| [List Rankings](actions/get-rankings.md) | read | Retrieves historical poll rankings from College Football Data. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar](actions/get-calendar.md) | read | Retrieves season calendar information from College Football Data. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Adjusted Team Season Stats](actions/get-adjusted-team-season-stats.md) | read | Retrieves opponent-adjusted team season statistics from College Football Data. |
| [List Advanced Season Stats](actions/get-advanced-season-stats.md) | read | Retrieves advanced team season statistics from College Football Data. |
| [List Draft Teams](actions/get-draft-teams.md) | read | Retrieves NFL teams from College Football Data. |
| [List Elo](actions/get-elo.md) | read | Retrieves historical Elo ratings from College Football Data. |
| [List F B S Teams](actions/get-fbs-teams.md) | read | Retrieves FBS teams from College Football Data. |
| [List F P I](actions/get-fpi.md) | read | Retrieves historical FPI ratings from College Football Data. |
| [Get Matchup](actions/get-matchup.md) | read | Retrieves historical team matchup details from College Football Data. |
| [List Predicted Points Added By Team](actions/get-predicted-points-added-by-team.md) | read | Retrieves team PPA metrics by season from College Football Data. |
| [List Records](actions/get-records.md) | read | Retrieves historical team records from College Football Data. |
| [List S P](actions/get-sp.md) | read | Retrieves SP+ ratings from College Football Data. |
| [List S R S](actions/get-srs.md) | read | Retrieves historical SRS ratings from College Football Data. |
| [List Talent](actions/get-talent.md) | read | Retrieves team talent composite data from College Football Data. |
| [List Team Recruiting Rankings](actions/get-team-recruiting-rankings.md) | read | Retrieves team recruiting rankings from College Football Data. |
| [List Team Stats](actions/get-team-stats.md) | read | Retrieves team season statistics from College Football Data. |
| [List Teams](actions/get-teams.md) | read | Retrieves team information from College Football Data. |
| [List Teams A T S](actions/get-teams-ats.md) | read | Retrieves team ATS summaries from College Football Data. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Coaches](actions/get-coaches.md) | read | Retrieves historical head coach records from College Football Data. |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user account details from College Football Data. |

