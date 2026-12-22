# EMnify: Get Endpoint Usage And Cost Statistics

Retrieves endpoint usage and cost statistics from EMnify.

```
POST https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-usage-and-cost-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EMnify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-usage-and-cost-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "string",
    "endpointId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-usage-and-cost-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authToken": "string",
      "endpointId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authToken` | string | yes | Auth token from Retrieve Authentication Token. |
| `endpointId` | number | yes | Endpoint ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lastHour": {
        "data": {
          "rx": [
            {}
          ],
          "tx": [
            {}
          ]
        },
        "sms": {
          "rx": [
            {}
          ],
          "tx": [
            {}
          ]
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastHour.data.rx[]` | object |  |
| `lastHour.data.tx[]` | object |  |
| `lastHour.sms.rx[]` | object |  |
| `lastHour.sms.tx[]` | object |  |

## Native endpoint

Through the native EMnify API, this operation is `GET /endpoint/:endpoint_id/stats` (base URL `https://cdn.emnify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-endpoint-usage-and-cost-statistics.md) for the provider-specific parameters and requirements.

