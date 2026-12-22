# Wrike: List Custom Fields

Finds custom fields in Wrike.

```
POST https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrike `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-custom-fields/run', {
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
      "accountId": "string",
      "dataUsageStatistics": {},
      "description": "string",
      "id": "string",
      "settings": {},
      "sharedIds": [
        "string"
      ],
      "sharing": "string",
      "spaceId": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `dataUsageStatistics` | object |  |
| `description` | string |  |
| `id` | string |  |
| `settings` | object |  |
| `sharedIds` | array<string> |  |
| `sharing` | string |  |
| `spaceId` | string |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Wrike API, this operation is `GET /customfields` (base URL `https://{{credentials.accessTokenRequest.host}}/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-fields.md) for the provider-specific parameters and requirements.

