# <img src="https://images.mindcloud.co/apps/icons/the-sports-db_1776175681678.png" alt="TheSportsDB logo" width="28" height="28"> TheSportsDB: Universal API

Access public sports data from TheSportsDB, including leagues, teams, players, events, venues, standings, schedules, and TV listings from the free v1 API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/theSportsDB/latest
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thesportsdb.com/
- **Vendor API docs:** https://www.thesportsdb.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List All Sports](actions/list-all-sports.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theSportsDB/actions/list-all-sports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List All Countries](actions/list-all-countries.md) | read | Retrieves all supported countries from TheSportsDB. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from TheSportsDB by ID. |
| [List Events By Day](actions/list-events-by-day.md) | read | Retrieves events in TheSportsDB for a specific day. |
| [List League Season Events](actions/list-league-season-events.md) | read | Retrieves league events in TheSportsDB by season. |
| [List Next League Events](actions/list-next-league-events.md) | read | Retrieves upcoming events for a league in TheSportsDB. |
| [List Next Team Events](actions/list-next-team-events.md) | read | Retrieves upcoming events for a team in TheSportsDB. |
| [List Previous League Events](actions/list-previous-league-events.md) | read | Retrieves recent events for a league in TheSportsDB. |
| [List Previous Team Events](actions/list-previous-team-events.md) | read | Retrieves recent events for a team in TheSportsDB. |
| [Search Events](actions/search-events.md) | read | Finds events in TheSportsDB by event name. |
| [Search Events By Filename](actions/search-events-by-filename.md) | read | Finds events in TheSportsDB by event filename. |

### Event Highlight

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Highlights By Day](actions/list-event-highlights-by-day.md) | read | Retrieves event highlights in TheSportsDB for a specific day. |

### Event Lineup Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Lineup](actions/list-event-lineup.md) | read | Retrieves event lineups from TheSportsDB by event ID. |

### Event Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Results](actions/list-event-results.md) | read | Retrieves event results from TheSportsDB by event ID. |

### Event Statistic

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Statistics](actions/list-event-statistics.md) | read | Retrieves event statistics from TheSportsDB by event ID. |

### Event Timeline Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Timeline](actions/list-event-timeline.md) | read | Retrieves event timeline entries from TheSportsDB by event ID. |

### Former Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Player Former Teams](actions/list-player-former-teams.md) | read | Retrieves former teams for a player in TheSportsDB. |

### League

| Action | Operation | Description |
| --- | --- | --- |
| [Get League](actions/get-league.md) | read | Retrieves a league from TheSportsDB by ID. |
| [List All Leagues](actions/list-all-leagues.md) | read | Retrieves all leagues listed in TheSportsDB. |
| [List Leagues By Country And Sport](actions/list-leagues-by-country-and-sport.md) | read | Retrieves leagues in TheSportsDB by country and sport. |

### League Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Get League Table](actions/get-league-table.md) | read | Retrieves a league table from TheSportsDB by league and season. |

### Player

| Action | Operation | Description |
| --- | --- | --- |
| [Get Player](actions/get-player.md) | read | Retrieves a player from TheSportsDB by ID. |
| [List Team Players](actions/list-team-players.md) | read | Retrieves players for a team in TheSportsDB. |
| [Search Players](actions/search-players.md) | read | Finds players in TheSportsDB by player name. |

### Player Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List Player Contracts](actions/list-player-contracts.md) | read | Retrieves player contracts from TheSportsDB by player ID. |

### Player Honour

| Action | Operation | Description |
| --- | --- | --- |
| [List Player Honours](actions/list-player-honours.md) | read | Retrieves player honours from TheSportsDB by player ID. |

### Player Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Player Milestones](actions/list-player-milestones.md) | read | Retrieves player milestones from TheSportsDB by player ID. |

### Player Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Player Results](actions/list-player-results.md) | read | Retrieves player results from TheSportsDB by player ID. |

### Season

| Action | Operation | Description |
| --- | --- | --- |
| [List League Seasons](actions/list-league-seasons.md) | read | Retrieves league seasons from TheSportsDB by league ID. |

### Sport

| Action | Operation | Description |
| --- | --- | --- |
| [List All Sports](actions/list-all-sports.md) | read | Retrieves all sport categories from TheSportsDB. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from TheSportsDB by ID. |
| [List Teams By League Name](actions/list-teams-by-league-name.md) | read | Retrieves teams in TheSportsDB by league name. |
| [List Teams By Sport And Country](actions/list-teams-by-sport-and-country.md) | read | Retrieves teams in TheSportsDB by sport and country. |
| [Search Teams](actions/search-teams.md) | read | Finds teams in TheSportsDB by team name. |

### Team Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Equipment](actions/get-team-equipment.md) | read | Retrieves team equipment from TheSportsDB by team ID. |

### Tv Event

| Action | Operation | Description |
| --- | --- | --- |
| [List TV Events](actions/list-tv-events.md) | read | Retrieves televised events in TheSportsDB for a specific day. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Venue](actions/get-venue.md) | read | Retrieves a venue from TheSportsDB by ID. |
| [Search Venues](actions/search-venues.md) | read | Finds venues in TheSportsDB by venue name. |

