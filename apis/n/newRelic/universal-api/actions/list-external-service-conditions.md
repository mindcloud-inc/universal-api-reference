# New Relic: List External Service Conditions

Retrieves external service conditions from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-external-service-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-external-service-conditions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-external-service-conditions/run', {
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
| `policyId` | number | yes | Filter external service conditions by alert policy ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "external_service_conditions": [
        {
          "enabled": true,
          "entities": [
            [
              1
            ]
          ],
          "external_service_url": "https://example.com",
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
          ]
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
| `external_service_conditions[].enabled` | boolean |  |
| `external_service_conditions[].entities[]` | array<number> |  |
| `external_service_conditions[].external_service_url` | string |  |
| `external_service_conditions[].id` | number |  |
| `external_service_conditions[].metric` | string |  |
| `external_service_conditions[].name` | string |  |
| `external_service_conditions[].runbook_url` | string |  |
| `external_service_conditions[].terms[].duration` | string |  |
| `external_service_conditions[].terms[].operator` | string |  |
| `external_service_conditions[].terms[].priority` | string |  |
| `external_service_conditions[].terms[].threshold` | string |  |
| `external_service_conditions[].terms[].time_function` | string |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /alerts_external_service_conditions.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-external-service-conditions.md) for the provider-specific parameters and requirements.

