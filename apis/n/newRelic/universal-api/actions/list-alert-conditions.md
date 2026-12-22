# New Relic: List Alert Conditions

Retrieves alert conditions from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-conditions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-alert-conditions/run', {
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
| `policyId` | number | yes | Filter alert conditions by alert policy ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conditions": [
        {
          "condition_scope": "string",
          "enabled": true,
          "entities": [
            [
              1
            ]
          ],
          "id": 1,
          "metric": "string",
          "name": "Ava Chen",
          "runbook_url": "https://example.com",
          "terms": [
            {
              "duration": "string",
              "operator": "string",
              "priority": "string",
              "threshold": "string",
              "time_function": "string"
            }
          ],
          "type": "string",
          "violation_close_timer": 1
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
| `conditions[].condition_scope` | string |  |
| `conditions[].enabled` | boolean |  |
| `conditions[].entities[]` | array<number> |  |
| `conditions[].id` | number |  |
| `conditions[].metric` | string |  |
| `conditions[].name` | string |  |
| `conditions[].runbook_url` | string |  |
| `conditions[].terms[].duration` | string |  |
| `conditions[].terms[].operator` | string |  |
| `conditions[].terms[].priority` | string |  |
| `conditions[].terms[].threshold` | string |  |
| `conditions[].terms[].time_function` | string |  |
| `conditions[].type` | string |  |
| `conditions[].violation_close_timer` | number |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /alerts_conditions.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alert-conditions.md) for the provider-specific parameters and requirements.

