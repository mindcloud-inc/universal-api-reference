# ThingsBoard: Find Related Entities

Finds entities related to a record in ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/find-related-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/find-related-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/find-related-entities/run', {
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
      "": [
        {
          "from": {
            "entityType": "string",
            "id": "string"
          },
          "to": {
            "entityType": "string",
            "id": "string"
          },
          "type": "string",
          "typeGroup": "string",
          "version": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].from.entityType` | string |  |
| `[].from.id` | string |  |
| `[].to.entityType` | string |  |
| `[].to.id` | string |  |
| `[].type` | string |  |
| `[].typeGroup` | string |  |
| `[].version` | number |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `POST /relations` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-related-entities.md) for the provider-specific parameters and requirements.

