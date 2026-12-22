# xMatters: Get integration logs

Retrieves integration logs from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-integration-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-integration-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-integration-logs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `integrationId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "by": {
            "firstName": "Ava",
            "id": "string",
            "lastName": "Chen",
            "recipientType": "string",
            "targetName": "Ava Chen"
          },
          "completed": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "integration": {
            "id": "string",
            "links": {
              "self": "https://example.com"
            },
            "name": "Ava Chen",
            "plan": {
              "id": "string",
              "links": {
                "self": "https://example.com"
              }
            }
          },
          "remoteAddress": "string",
          "requestHeaders": {
            "request": "string",
            "requestId": "string",
            "requestMethod": "string",
            "requestParameters": {
              "request": "string",
              "status": "string",
              "url": "https://example.com"
            }
          }
        }
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data[].by.firstName` | string |  |
| `data[].by.id` | string |  |
| `data[].by.lastName` | string |  |
| `data[].by.recipientType` | string |  |
| `data[].by.targetName` | string |  |
| `data[].completed` | date |  |
| `data[].id` | string |  |
| `data[].integration.id` | string |  |
| `data[].integration.links.self` | string |  |
| `data[].integration.name` | string |  |
| `data[].integration.plan.id` | string |  |
| `data[].integration.plan.links.self` | string |  |
| `data[].remoteAddress` | string |  |
| `data[].requestHeaders.request` | string |  |
| `data[].requestHeaders.requestId` | string |  |
| `data[].requestHeaders.requestMethod` | string |  |
| `data[].requestHeaders.requestParameters.request` | string |  |
| `data[].requestHeaders.requestParameters.status` | string |  |
| `data[].requestHeaders.requestParameters.url` | string |  |
| `total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET integrations/{integrationId}/logs` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-integration-logs.md) for the provider-specific parameters and requirements.

