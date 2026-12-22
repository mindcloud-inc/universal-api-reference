# New Relic: List Multi-Location Synthetics Conditions

Retrieves multi-location synthetics conditions from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-multi-location-synthetics-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-multi-location-synthetics-conditions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-multi-location-synthetics-conditions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policyId` | number | yes | New Relic alert policy ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "location_failure_conditions": [
        {
          "enabled": true,
          "entities": [
            [
              1
            ]
          ],
          "id": 1,
          "monitor_id": "string",
          "name": "Ava Chen",
          "runbook_url": "https://example.com"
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
| `location_failure_conditions[].enabled` | boolean |  |
| `location_failure_conditions[].entities[]` | array<number> |  |
| `location_failure_conditions[].id` | number |  |
| `location_failure_conditions[].monitor_id` | string |  |
| `location_failure_conditions[].name` | string |  |
| `location_failure_conditions[].runbook_url` | string |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /alerts_location_failure_conditions/policies/:policyId.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-multi-location-synthetics-conditions.md) for the provider-specific parameters and requirements.

