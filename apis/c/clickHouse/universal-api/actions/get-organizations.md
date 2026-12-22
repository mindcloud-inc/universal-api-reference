# ClickHouse: Get Organizations



```
POST https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "enableCoreDumps": true,
      "id": "string",
      "name": "Ava Chen",
      "privateEndpoints": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Organization creation timestamp. |
| `enableCoreDumps` | boolean | Whether core dumps are enabled for the organization. |
| `id` | string | ClickHouse organization ID. |
| `name` | string | Organization name. |
| `privateEndpoints` | array<object> | Private endpoints configured for the organization. |

## Native endpoint

Through the native ClickHouse API, this operation is `GET /v1/organizations` (base URL `https://api.clickhouse.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organizations.md) for the provider-specific parameters and requirements.

