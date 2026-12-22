# Socket: View Report

Retrieves an uploaded report from Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/view-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/view-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/view-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "healthy": true,
      "id": "string",
      "issues": [
        {
          "type": "string",
          "value": {
            "category": "string",
            "description": "string",
            "label": "string",
            "locations": "string",
            "props": {},
            "severity": "string",
            "usage": "string"
          }
        }
      ],
      "score": {
        "avgLicense": 1,
        "avgMaintenance": 1,
        "avgQuality": 1,
        "avgSupplyChainRisk": 1,
        "avgVulnerability": 1
      },
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `healthy` | boolean |  |
| `id` | string |  |
| `issues` | array<object> |  |
| `issues[]` | object |  |
| `issues[].type` | string |  |
| `issues[].value` | object |  |
| `issues[].value.category` | string |  |
| `issues[].value.description` | string |  |
| `issues[].value.label` | string |  |
| `issues[].value.locations` | string |  |
| `issues[].value.props` | object |  |
| `issues[].value.severity` | string |  |
| `issues[].value.usage` | string |  |
| `score` | object |  |
| `score.avgLicense` | number |  |
| `score.avgMaintenance` | number |  |
| `score.avgQuality` | number |  |
| `score.avgSupplyChainRisk` | number |  |
| `score.avgVulnerability` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Socket API, this operation is `GET /report/view/:id` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-report.md) for the provider-specific parameters and requirements.

