# New Relic: List NRQL Conditions

Retrieves NRQL conditions from New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-nrql-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-nrql-conditions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/list-nrql-conditions/run', {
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
| `policyId` | number | yes | Filter NRQL conditions by alert policy ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nrql_conditions": [
        {
          "enabled": true,
          "id": 1,
          "name": "Ava Chen",
          "nrql": {
            "query": "string"
          },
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
| `nrql_conditions[].enabled` | boolean |  |
| `nrql_conditions[].id` | number |  |
| `nrql_conditions[].name` | string |  |
| `nrql_conditions[].nrql.query` | string |  |
| `nrql_conditions[].runbook_url` | string |  |
| `nrql_conditions[].terms[].duration` | string |  |
| `nrql_conditions[].terms[].operator` | string |  |
| `nrql_conditions[].terms[].priority` | string |  |
| `nrql_conditions[].terms[].threshold` | string |  |
| `nrql_conditions[].terms[].time_function` | string |  |

## Native endpoint

Through the native New Relic API, this operation is `GET /alerts_nrql_conditions.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nrql-conditions.md) for the provider-specific parameters and requirements.

