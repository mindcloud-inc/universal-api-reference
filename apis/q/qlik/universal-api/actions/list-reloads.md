# Qlik: List Reloads

Retrieves reloads from your Qlik tenant.

```
POST https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-reloads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qlik `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-reloads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "65b8f2a1f4b0c2d3e4f56789"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qlik/actions/list-reloads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "65b8f2a1f4b0c2d3e4f56789"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Qlik app ID to list reloads for. Example: `65b8f2a1f4b0c2d3e4f56789`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "appId": "string",
          "endTime": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "startTime": "2026-05-07T12:00:00.000Z",
          "status": "string",
          "type": "string"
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
| `data[].appId` | string |  |
| `data[].endTime` | date |  |
| `data[].id` | string |  |
| `data[].startTime` | date |  |
| `data[].status` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Qlik API, this operation is `GET /api/v1/reloads` (base URL `https://{{credentials.tenantHost}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-reloads.md) for the provider-specific parameters and requirements.

