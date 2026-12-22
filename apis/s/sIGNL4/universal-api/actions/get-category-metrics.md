# SIGNL4: Get Category Metrics

Retrieves category metrics from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-category-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-category-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "categoryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-category-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "categoryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | ID of the team the category belongs to |
| `categoryId` | string | yes | ID of the category to get |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": "string",
      "last24h": 1,
      "lastAlert": "2026-05-07T12:00:00.000Z",
      "subscriberCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | string |  |
| `last24h` | number |  |
| `lastAlert` | date |  |
| `subscriberCount` | number |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/categories/{teamId}/{categoryId}/metrics` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-category-metrics.md) for the provider-specific parameters and requirements.

