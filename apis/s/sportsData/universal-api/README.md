# <img src="https://images.mindcloud.co/apps/icons/sports-data_1775752893224.png" alt="SportsData logo" width="28" height="28"> SportsData: Universal API

Access SportsDataIO sports data APIs for schedules, scores, standings, teams, players, odds, and related league data across supported sports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sportsData/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sportsdata.io
- **Vendor API docs:** https://sportsdata.io/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [NFL Team Profiles](actions/n-fl-team-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sportsData/actions/n-fl-team-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Game

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Games By Date](actions/nba-games-by-date.md) | read | Retrieves NBA games from SportsData by date. |
| [NBA Games By Season](actions/nba-games-by-season.md) | read | Retrieves NBA games from SportsData by season. |
| [NFL Schedules By Season](actions/nfl-schedules-by-season.md) | read | Retrieves NFL schedules from SportsData by season. |
| [NFL Scores By Week](actions/nfl-scores-by-week.md) | read | Retrieves NFL scores from SportsData by week. |

### News

| Action | Operation | Description |
| --- | --- | --- |
| [NBA News](actions/nba-news.md) | read | Retrieves NBA news from SportsData. |
| [NFL News](actions/nfl-news.md) | read | Retrieves NFL news from SportsData. |
| [NFL News By Team](actions/nfl-news-by-team.md) | read | Retrieves NFL news from SportsData by team. |

### Player

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Active Players Basic](actions/nba-active-players-basic.md) | read | Retrieves active NBA player profiles from SportsData. |
| [NBA Free Agents](actions/nba-free-agents.md) | read | Retrieves NBA free agents from SportsData. |
| [NBA Players](actions/nba-players.md) | read | Retrieves active NBA player details from SportsData. |
| [NFL Free Agents](actions/nfl-free-agents.md) | read | Retrieves NFL free agents from SportsData. |
| [NFL Players](actions/nfl-players.md) | read | Retrieves NFL player details from SportsData. |
| [NFL Players By Team](actions/nfl-players-by-team.md) | read | Retrieves NFL player details from SportsData by team. |

### Referee

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Referees](actions/nba-referees.md) | read | Retrieves NBA referees from SportsData. |
| [NFL Referees](actions/nfl-referees.md) | read | Retrieves NFL referees from SportsData. |

### Season

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Current Season](actions/nba-current-season.md) | read | Retrieves the current NBA season from SportsData. |
| [NFL Current Season](actions/nfl-current-season.md) | read | Retrieves the current NFL season from SportsData. |

### Stadium

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Stadiums](actions/nba-stadiums.md) | read | Retrieves NBA stadiums from SportsData. |
| [NFL Stadiums](actions/nfl-stadiums.md) | read | Retrieves NFL stadiums from SportsData. |

### Standing

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Standings](actions/nba-standings.md) | read | Retrieves NBA standings from SportsData. |
| [NFL Standings](actions/nfl-standings.md) | read | Retrieves NFL standings from SportsData. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [NBA Team Profiles](actions/n-ba-team-profiles.md) | read | Retrieves active NBA team profiles from SportsData. |
| [NFL Team Profiles](actions/n-fl-team-profiles.md) | read | Retrieves active NFL team profiles from SportsData. |

### Week

| Action | Operation | Description |
| --- | --- | --- |
| [NFL Current Week](actions/nfl-current-week.md) | read | Retrieves the current NFL week from SportsData. |

