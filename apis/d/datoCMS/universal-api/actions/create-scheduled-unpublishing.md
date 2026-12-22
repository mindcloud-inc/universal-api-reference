# DatoCMS: Create Scheduled Unpublishing

Creates a scheduled unpublishing in DatoCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-unpublishing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DatoCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-unpublishing/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/create-scheduled-unpublishing/run', {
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
| `scheduledAt` | date | yes | ISO-8601 datetime for unpublishing. Example: `2026-03-10T12:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "contentInLocales": "string",
        "unpublishingScheduledAt": "2026-05-07T12:00:00.000Z"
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
| `attributes.contentInLocales` | string |  |
| `attributes.unpublishingScheduledAt` | date |  |
| `id` | string |  |
| `relationships.item.data.id` | string |  |
| `relationships.item.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native DatoCMS API, this operation is `POST /items/:itemId/scheduled-unpublishing` (base URL `https://site-api.datocms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-scheduled-unpublishing.md) for the provider-specific parameters and requirements.

