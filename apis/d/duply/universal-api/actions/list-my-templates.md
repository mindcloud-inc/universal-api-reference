# Duply: List My Templates

Retrieves your saved templates from Duply.

```
POST https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-my-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Duply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-my-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/duply/actions/list-my-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "contentJson": {
        "containerBackground": "string",
        "containerHeight": 1,
        "containerName": "Ava Chen",
        "containerWidth": 1
      },
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "variantName": [
        "Ava Chen"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentJson.containerBackground` | string |  |
| `contentJson.containerHeight` | number |  |
| `contentJson.containerName` | string |  |
| `contentJson.containerWidth` | number |  |
| `created` | date |  |
| `id` | string |  |
| `updated` | date |  |
| `variantName[]` | string |  |

## Native endpoint

Through the native Duply API, this operation is `GET /template` (base URL `https://gen.duply.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-my-templates.md) for the provider-specific parameters and requirements.

