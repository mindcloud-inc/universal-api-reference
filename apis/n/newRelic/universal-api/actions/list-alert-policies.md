# New Relic: List Alert Policies

Retrieves alert policies from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-policies/run', {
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
      "policies": [
        {
          "created_at": 1,
          "id": 1,
          "incident_preference": "string",
          "name": "Ava Chen",
          "updated_at": 1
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
| `policies[].created_at` | number |  |
| `policies[].id` | number |  |
| `policies[].incident_preference` | string |  |
| `policies[].name` | string |  |
| `policies[].updated_at` | number |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /alerts_policies.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alert-policies.md) for the provider-specific parameters and requirements.

