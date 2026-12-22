# <img src="https://images.mindcloud.co/apps/icons/rapid-apirestplatform-api_1775591504204.png" alt="RapidAPI logo" width="28" height="28"> RapidAPI: Universal API

RapidAPI Enterprise Hub REST Platform API draft wrapper for the publicly documented app, API, user, organization, and team management REST example surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rapidAPI/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rapidapi.com
- **Vendor API docs:** https://docs.rapidapi.com/docs/platform-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Api

| Action | Operation | Description |
| --- | --- | --- |
| [List APIs](actions/list-apis.md) | read | Retrieves APIs from RapidAPI. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List App Keys](actions/list-app-keys.md) | read | Retrieves app keys from RapidAPI. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves app details from RapidAPI. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from RapidAPI. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from RapidAPI. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Entity Roles](actions/list-entity-roles.md) | read | Retrieves roles for an entity in RapidAPI. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Teams](actions/list-organization-teams.md) | read | Retrieves teams for a RapidAPI organization. |
| [List User Teams](actions/list-user-teams.md) | read | Retrieves teams for a RapidAPI user. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from RapidAPI. |
| [Update User](actions/update-user.md) | update | Updates an existing user in RapidAPI. |

