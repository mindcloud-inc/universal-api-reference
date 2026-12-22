# DatoCMS: Create Scheduled Publication

Creates a scheduled publication in DatoCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-publication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DatoCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-publication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "string",
    "scheduledAt": "2026-03-10T12:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-publication/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "string",
      "scheduledAt": "2026-03-10T12:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | string | yes | Record ID. |
| `scheduledAt` | date | yes | ISO-8601 datetime for publication. Example: `2026-03-10T12:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "publicationScheduledAt": "2026-05-07T12:00:00.000Z",
        "selectivePublication": "string"
      },
      "id": "string",
      "relationships": {
        "item": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.publicationScheduledAt` | date |  |
| `attributes.selectivePublication` | string |  |
| `id` | string |  |
| `relationships.item.data.id` | string |  |
| `relationships.item.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native DatoCMS API, this operation is `POST /items/:itemId/scheduled-publication` (base URL `https://site-api.datocms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-scheduled-publication.md) for the provider-specific parameters and requirements.

