# <img src="https://images.mindcloud.co/apps/icons/apple-icon-180x180_1775165146626.png" alt="Teyuto logo" width="28" height="28"> Teyuto: Universal API

Manage channels, videos, live streams, and OTT content on Teyuto's video platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teyuto/latest
- **Category:** Communication / Video Communications
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teyuto.com/
- **Vendor API docs:** https://apidocs.teyuto.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teyuto/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel Settings](actions/get-channel-settings.md) | read | Retrieves current channel settings from Teyuto. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a specific collection from Teyuto. |
| [List Collections](actions/list-collections.md) | read | Retrieves all collections from a Teyuto channel. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing authenticated Teyuto session. |
| [Generate Session](actions/generate-session.md) | create | Creates an authenticated session in Teyuto. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Teyuto. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Teyuto. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from Teyuto. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Teyuto. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collections Analytics](actions/get-collections-analytics.md) | read | Retrieves collection analytics from a Teyuto channel. |
| [Get General Analytics](actions/get-general-analytics.md) | read | Retrieves general analytics from a Teyuto channel. |
| [Get Video](actions/get-video.md) | read | Retrieves a specific video from Teyuto. |
| [Get Videos Analytics](actions/get-videos-analytics.md) | read | Retrieves video analytics from a Teyuto channel. |
| [List Packages](actions/list-packages.md) | read | Retrieves all packages from a Teyuto channel. |
| [List Restreams](actions/list-restreams.md) | read | Retrieves all restreams from a Teyuto channel. |
| [List Videos](actions/list-videos.md) | read | Retrieves all videos from a Teyuto channel. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Teyuto. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Teyuto. |
| [List Users](actions/list-users.md) | read | Retrieves all users from a Teyuto account. |

