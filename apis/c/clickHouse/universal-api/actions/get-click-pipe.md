# ClickHouse: Get ClickPipe



```
POST https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-click-pipe/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickHouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-click-pipe/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "serviceId": "string",
    "clickPipeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-click-pipe/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "serviceId": "string",
      "clickPipeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | ID of the organization that owns the service. |
| `serviceId` | string | yes | ID of the requested service. |
| `clickPipeId` | string | yes | ID of the requested ClickPipe. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "destination": {},
      "fieldMappings": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "scaling": {},
      "serviceId": "string",
      "settings": {},
      "source": {},
      "state": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | ClickPipe creation timestamp. |
| `destination` | object | ClickPipe destination configuration. |
| `fieldMappings` | array<object> | ClickPipe field mappings. |
| `id` | string | Unique ClickPipe ID. |
| `name` | string | ClickPipe name. |
| `scaling` | object | ClickPipe scaling configuration. |
| `serviceId` | string | Service ID this ClickPipe belongs to. |
| `settings` | object | ClickPipe settings. |
| `source` | object | ClickPipe source configuration. |
| `state` | string | Current lifecycle state of the ClickPipe. |
| `updatedAt` | date | ClickPipe last update timestamp. |

## Native endpoint

Through the native ClickHouse API, this operation is `GET /v1/organizations/[:organizationId]/services/[:serviceId]/clickpipes/[:clickPipeId]` (base URL `https://api.clickhouse.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-click-pipe.md) for the provider-specific parameters and requirements.

