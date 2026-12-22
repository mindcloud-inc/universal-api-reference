# <img src="https://images.mindcloud.co/apps/icons/favicon-support-myownconference-com-48x48_1776802902140.png" alt="MyOwnConference logo" width="28" height="28"> MyOwnConference: Universal API

MyOwnConference is a webinar platform for scheduling webinars, managing attendees and moderators, and controlling webinar automation through the MyOwnConference public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myOwnConference/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://myownconference.com
- **Vendor API docs:** https://support.myownconference.com/en/article/myownconference-public-api-o6or9a/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myOwnConference/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List webinars](actions/list-webinars.md) | read | Retrieves scheduled webinars from MyOwnConference. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get profile](actions/get-profile.md) | read | Retrieves the current MyOwnConference account profile. |

