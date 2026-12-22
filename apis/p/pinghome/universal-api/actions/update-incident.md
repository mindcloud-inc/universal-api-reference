# Pinghome: Update Incident

Updates an existing incident in Pinghome.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/update-incident/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinghome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/update-incident/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "incidentId": "ea719d39-5dae-46f4-b85e-ed881772af2e",
    "name": "MindCloud Test Incident Updated",
    "description": "Updated by MindCloud action test",
    "urgency": "high"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/update-incident/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "incidentId": "ea719d39-5dae-46f4-b85e-ed881772af2e",
      "name": "MindCloud Test Incident Updated",
      "description": "Updated by MindCloud action test",
      "urgency": "high"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `incidentId` | string | yes | Incident ID to update. Example: `ea719d39-5dae-46f4-b85e-ed881772af2e`. |
| `status` | string | no | Incident lifecycle status. |
| `name` | string | yes | Updated incident name. Example: `MindCloud Test Incident Updated`. |
| `description` | string | yes | Updated incident description. Example: `Updated by MindCloud action test`. |
| `urgency` | string | yes | Updated incident urgency. Example: `high`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pinghome API returns.

## Native endpoint

Through the native Pinghome API, this operation is `PUT /incident-cmd/v1/incident/:id` (base URL `https://api.pinghome.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-incident.md) for the provider-specific parameters and requirements.

