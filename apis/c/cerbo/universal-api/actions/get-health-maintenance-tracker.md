# Cerbo: Get Health Maintenance Tracker

Retrieves health maintenance tracker details from Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/get-health-maintenance-tracker/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/get-health-maintenance-tracker/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "health_maintenance_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/get-health-maintenance-tracker/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "health_maintenance_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `health_maintenance_id` | number | yes | The ID of the health maintenance tracker to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedby": "string",
      "applies_to": "string",
      "created": "string",
      "description": "string",
      "end_age": 1,
      "frequency": "string",
      "icd_codes": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "overrides": "string",
      "sex": "string",
      "start_age": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedby` | string |  |
| `applies_to` | string |  |
| `created` | string |  |
| `description` | string |  |
| `end_age` | number |  |
| `frequency` | string |  |
| `icd_codes` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `overrides` | string |  |
| `sex` | string |  |
| `start_age` | number |  |

## Native endpoint

Through the native Cerbo API, this operation is `GET /health_maintenance/:health_maintenance_id` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-health-maintenance-tracker.md) for the provider-specific parameters and requirements.

