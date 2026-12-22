# New Relic: Update Alert Policy

Updates an existing alert policy in New Relic.

```
POST https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/update-alert-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a New Relic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/update-alert-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyId": 1,
    "name": "Ava Chen",
    "incidentPreference": "PER_POLICY"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newRelic/actions/update-alert-policy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyId": 1,
      "name": "Ava Chen",
      "incidentPreference": "PER_POLICY"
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
| `name` | string | yes | Alert policy name. |
| `incidentPreference` | list | yes | How incidents are grouped for this policy. One of: `0`, `1`, `2`. Default: `PER_POLICY`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "policy": {
        "created_at": 1,
        "id": 1,
        "incident_preference": "string",
        "name": "Ava Chen",
        "updated_at": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `policy.created_at` | number |  |
| `policy.id` | number |  |
| `policy.incident_preference` | string |  |
| `policy.name` | string |  |
| `policy.updated_at` | number |  |

## Native endpoint

Through the native New Relic API, this operation is `PUT /alerts_policies/:policyId.json` (base URL `https://api.newrelic.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-alert-policy.md) for the provider-specific parameters and requirements.

