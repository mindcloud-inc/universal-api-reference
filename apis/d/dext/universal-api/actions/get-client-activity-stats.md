# Dext: Get Client Activity Stats

Retrieves client activity statistics from Dext.

```
POST https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client-activity-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dext `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client-activity-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client-activity-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | The Dext client identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annual": [
        "string"
      ],
      "monthlyAverage": [
        "string"
      ],
      "quarterlyAverage": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annual` | array |  |
| `monthlyAverage` | array |  |
| `quarterlyAverage` | array |  |

## Native endpoint

Through the native Dext API, this operation is `GET /clients/:client_id/activity-stats` (base URL `https://api.precision.dext.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-activity-stats.md) for the provider-specific parameters and requirements.

