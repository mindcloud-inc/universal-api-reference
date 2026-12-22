# Kontent.ai: Retrieve content item

Retrieves a content item from Kontent.ai by codename.

```
POST https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/retrieve-content-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kontent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/retrieve-content-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "environmentId": "string",
    "itemCodename": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kontentai/actions/retrieve-content-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "environmentId": "string",
      "itemCodename": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `environmentId` | string | yes | Kontent.ai project environment identifier. |
| `itemCodename` | string | yes | Content item codename. |
| `language` | string | no | Language codename used to localize returned content. Example: `en-US`. |
| `depth` | number | no | How many levels of linked content to include. Example: `1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `elements` | string | no | Comma-separated element codenames to include. Accepts multiple values in one string, delimited by `,`. |
| `excludeElements` | string | no | Comma-separated element codenames to exclude. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "elements": {},
      "system": {
        "codename": "Ava Chen",
        "collection": "string",
        "id": "string",
        "language": "string",
        "last_modified": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `elements` | object | Content item element values. |
| `system.codename` | string | Content item codename. |
| `system.collection` | string | Collection codename. |
| `system.id` | string | Content item system ID. |
| `system.language` | string | Language codename. |
| `system.last_modified` | date | Last modified timestamp. |
| `system.name` | string | Content item display name. |
| `system.type` | string | Content type codename. |

## Native endpoint

Through the native Kontent.ai API, this operation is `GET /:environment_id/items/:item_codename` (base URL `https://deliver.kontent.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-content-item.md) for the provider-specific parameters and requirements.

