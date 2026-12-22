# <img src="https://images.mindcloud.co/apps/icons/strava_1772574690082.png" alt="Strava logo" width="28" height="28"> Strava: Universal API

Track activities, analyze performance, plan routes, and share workouts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/strava/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.strava.com
- **Vendor API docs:** https://developers.strava.com/docs/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated Athlete](actions/get-authenticated-athlete.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strava/actions/get-authenticated-athlete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Strava. |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Strava by ID. |
| [List Athlete Activities](actions/list-athlete-activities.md) | read | Retrieves activities for the authenticated athlete from Strava. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in Strava. |

### Athlete

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated Athlete](actions/get-authenticated-athlete.md) | read | Retrieves the authenticated athlete profile from Strava. |
| [List Activity Kudoers](actions/list-activity-kudoers.md) | read | Retrieves kudoers for a Strava activity. |

### Athletestats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Athlete Stats](actions/get-athlete-stats.md) | read | Retrieves athlete statistics for a Strava athlete. |

### Club

| Action | Operation | Description |
| --- | --- | --- |
| [List Athlete Clubs](actions/list-athlete-clubs.md) | read | Retrieves clubs for the authenticated athlete from Strava. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Comments](actions/list-activity-comments.md) | read | Retrieves comments for a Strava activity. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route](actions/get-route.md) | read | Retrieves a route from Strava by ID. |
| [List Athlete Routes](actions/list-athlete-routes.md) | read | Retrieves routes for a Strava athlete. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from Strava by ID. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload](actions/get-upload.md) | read | Retrieves an activity upload from Strava. |
| [Upload Activity](actions/upload-activity.md) | create | Creates a new activity upload in Strava. |

### Zones

| Action | Operation | Description |
| --- | --- | --- |
| [Get Athlete Zones](actions/get-athlete-zones.md) | read | Retrieves the authenticated athlete zones from Strava. |

