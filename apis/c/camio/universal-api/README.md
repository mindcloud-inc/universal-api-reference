# <img src="https://images.mindcloud.co/apps/icons/camio_1776361587349.png" alt="Camio logo" width="28" height="28"> Camio: Universal API

Monitor cameras, search video, manage settings, and automate alerts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/camio/latest
- **Category:** IT Operations / Observability
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://camio.com
- **Vendor API docs:** https://api.camio.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Connected Cameras](actions/list-connected-cameras.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/camio/actions/list-connected-cameras/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves the current account from Camio. |
| [List User Accounts](actions/list-user-accounts.md) | read | Retrieves user accounts from Camio. |

### Camera

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Cameras](actions/list-connected-cameras.md) | read | Retrieves connected cameras from Camio. |
| [Search Cameras](actions/search-cameras.md) | read | Finds cameras in Camio by search text. |

### Camio

| Action | Operation | Description |
| --- | --- | --- |
| [Create Camio](actions/create-camio.md) | create | Creates a Camio in Camio. |
| [Delete Camio](actions/delete-camio.md) | delete | Deletes a Camio from Camio. |
| [Get Camio](actions/get-camio.md) | read | Retrieves a Camio from Camio. |
| [List Camios](actions/list-camios.md) | read | Retrieves Camios from Camio. |
| [Update Camio Collaborators](actions/update-camio-collaborators.md) | update | Updates Camio collaborators in Camio. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from Camio. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Search Events](actions/search-events.md) | read | Finds video events in Camio by search text. |

### Pinned Query

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pinned Query](actions/create-pinned-query.md) | create | Creates a pinned query in Camio. |
| [Delete Pinned Query](actions/delete-pinned-query.md) | delete | Deletes a pinned query from Camio. |
| [List Pinned Queries](actions/list-pinned-queries.md) | read | Retrieves pinned queries from Camio. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Camio. |
| [Update Profile](actions/update-profile.md) | update | Updates a profile in Camio. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read | Retrieves settings from Camio. |
| [Update Settings](actions/update-settings.md) | update | Updates settings in Camio. |

### Upload Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload Token](actions/get-upload-token.md) | read | Retrieves an upload token from Camio. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves a user from Camio. |

