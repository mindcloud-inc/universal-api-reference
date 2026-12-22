# <img src="https://images.mindcloud.co/apps/icons/tvmaze-schedule-icon_1776796124529.png" alt="TVMaze Schedule logo" width="28" height="28"> TVMaze Schedule: Universal API

Access TVmaze's public TV schedule, show, episode, person, and update data through the free JSON REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tVMazeSchedule/latest
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tvmaze.com
- **Vendor API docs:** https://www.tvmaze.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Alternate List](actions/get-alternate-list.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tVMazeSchedule/actions/get-alternate-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (56)

### Alternate Episode

| Action | Operation | Description |
| --- | --- | --- |
| [List Alternate Episodes](actions/list-alternate-episodes.md) | read | Retrieves alternate episodes for a TVMaze list. |
| [List Alternate Episodes With Episodes](actions/list-alternate-episodes-with-episodes.md) | read | Retrieves alternate episodes with episode details from TVMaze. |

### Alternate List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alternate List](actions/get-alternate-list.md) | read | Retrieves an alternate list from TVMaze. |
| [Get Alternate List With Alternate Episodes](actions/get-alternate-list-with-alternate-episodes.md) | read | Retrieves a TVMaze alternate list with episodes. |
| [List Show Alternate Lists](actions/list-show-alternate-lists.md) | read | Retrieves alternate lists for a TVMaze show. |

### Cast Credit

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Guest Cast](actions/list-episode-guest-cast.md) | read | Retrieves guest cast for a TVMaze episode. |
| [List Person Cast Credits](actions/list-person-cast-credits.md) | read | Retrieves cast credits for a TVMaze person. |
| [List Person Cast Credits With Character](actions/list-person-cast-credits-with-character.md) | read | Retrieves TVMaze cast credits with embedded characters. |
| [List Person Cast Credits With Show](actions/list-person-cast-credits-with-show.md) | read | Retrieves TVMaze cast credits with embedded shows. |
| [List Person Guest Cast Credits](actions/list-person-guest-cast-credits.md) | read | Retrieves guest cast credits for a TVMaze person. |
| [List Show Cast](actions/list-show-cast.md) | read | Retrieves cast members for a TVMaze show. |

### Crew Credit

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Guest Crew](actions/list-episode-guest-crew.md) | read | Retrieves guest crew for a TVMaze episode. |
| [List Person Crew Credits](actions/list-person-crew-credits.md) | read | Retrieves crew credits for a TVMaze person. |
| [List Person Crew Credits With Show](actions/list-person-crew-credits-with-show.md) | read | Retrieves TVMaze crew credits with embedded shows. |
| [List Show Crew](actions/list-show-crew.md) | read | Retrieves crew members for a TVMaze show. |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode](actions/get-episode.md) | read | Retrieves an episode from TVMaze by ID. |
| [Get Episode By Number](actions/get-episode-by-number.md) | read | Retrieves a TVMaze episode by season and number. |
| [Get Episode With Show](actions/get-episode-with-show.md) | read | Retrieves a TVMaze episode with its show. |
| [List Episodes By Date](actions/list-episodes-by-date.md) | read | Retrieves TVMaze episodes for a show by airdate. |
| [List Full Schedule](actions/list-full-schedule.md) | read | Retrieves the full schedule from TVMaze. |
| [List Schedule](actions/list-schedule.md) | read | Retrieves the TV schedule from TVMaze. |
| [List Season Episodes](actions/list-season-episodes.md) | read | Retrieves episodes for a TVMaze season. |
| [List Season Episodes With Guest Cast](actions/list-season-episodes-with-guest-cast.md) | read | Retrieves TVMaze season episodes with guest cast. |
| [List Show Episodes](actions/list-show-episodes.md) | read | Retrieves episodes for a TVMaze show. |
| [List Show Episodes With Specials](actions/list-show-episodes-with-specials.md) | read | Retrieves all TVMaze show episodes including specials. |
| [List Web Schedule](actions/list-web-schedule.md) | read | Retrieves the web streaming schedule from TVMaze. |

### Guest Cast Credit

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Guest Cast Credits With Character](actions/list-person-guest-cast-credits-with-character.md) | read | Retrieves TVMaze guest cast credits with embedded characters. |
| [List Person Guest Cast Credits With Episode](actions/list-person-guest-cast-credits-with-episode.md) | read | Retrieves TVMaze guest cast credits with embedded episodes. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Show Images](actions/list-show-images.md) | read | Retrieves images for a TVMaze show. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from TVMaze by ID. |
| [Get Person With Cast Credits](actions/get-person-with-cast-credits.md) | read | Retrieves a TVMaze person with embedded cast credits. |
| [Get Person With Crew Credits](actions/get-person-with-crew-credits.md) | read | Retrieves a TVMaze person with embedded crew credits. |
| [Get Person With Guest Cast Credits](actions/get-person-with-guest-cast-credits.md) | read | Retrieves a TVMaze person with embedded guest cast credits. |
| [List People](actions/list-people.md) | read | Retrieves all person records from TVMaze. |
| [Search People](actions/search-people.md) | read | Finds people in TVMaze by name. |

### Person Update

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Updates](actions/list-person-updates.md) | read | Retrieves person update timestamps from TVMaze. |

### Season

| Action | Operation | Description |
| --- | --- | --- |
| [List Show Seasons](actions/list-show-seasons.md) | read | Retrieves seasons for a TVMaze show. |

### Show

| Action | Operation | Description |
| --- | --- | --- |
| [Get Show](actions/get-show.md) | read | Retrieves a show from TVMaze by ID. |
| [Get Show With AKAs](actions/get-show-with-akas.md) | read | Retrieves a TVMaze show with embedded aliases. |
| [Get Show With Alternate Lists](actions/get-show-with-alternate-lists.md) | read | Retrieves a TVMaze show with embedded alternate lists. |
| [Get Show With Cast](actions/get-show-with-cast.md) | read | Retrieves a TVMaze show with embedded cast. |
| [Get Show With Crew](actions/get-show-with-crew.md) | read | Retrieves a TVMaze show with embedded crew. |
| [Get Show With Episodes](actions/get-show-with-episodes.md) | read | Retrieves a TVMaze show with embedded episodes. |
| [Get Show With Images](actions/get-show-with-images.md) | read | Retrieves a TVMaze show with embedded images. |
| [Get Show With Next Episode](actions/get-show-with-next-episode.md) | read | Retrieves a TVMaze show with its next episode. |
| [Get Show With Previous Episode](actions/get-show-with-previous-episode.md) | read | Retrieves a TVMaze show with its previous episode. |
| [Get Show With Seasons](actions/get-show-with-seasons.md) | read | Retrieves a TVMaze show with embedded seasons. |
| [List Shows](actions/list-shows.md) | read | Retrieves all show records from TVMaze. |
| [Lookup Show By IMDb ID](actions/lookup-show-by-imdb-id.md) | read | Finds a TVMaze show by IMDb ID. |
| [Lookup Show By TheTVDB ID](actions/lookup-show-by-thetvdb-id.md) | read | Finds a TVMaze show by TheTVDB ID. |
| [Lookup Show By TVRage ID](actions/lookup-show-by-tvrage-id.md) | read | Finds a TVMaze show by TVRage ID. |
| [Search Shows](actions/search-shows.md) | read | Finds shows in TVMaze by name. |
| [Search Single Show](actions/search-single-show.md) | read | Finds a single show in TVMaze by name. |
| [Search Single Show With Episodes](actions/search-single-show-with-episodes.md) | read | Finds a single TVMaze show by name with episodes. |

### Show Alias

| Action | Operation | Description |
| --- | --- | --- |
| [List Show AKAs](actions/list-show-akas.md) | read | Retrieves aliases for a TVMaze show. |

### Show Update

| Action | Operation | Description |
| --- | --- | --- |
| [List Show Updates](actions/list-show-updates.md) | read | Retrieves show update timestamps from TVMaze. |

