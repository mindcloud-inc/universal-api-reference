# RO App: List Locations



```
POST https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RO App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-locations/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isArchived` | boolean | no | Filters locations by archived status |
| `legalEntityId` | number | no | Legal entity ID |
| `sort` | string | no | Defines the sorting order of returned results. Use a field name to sort ascending or prefix it with a minus sign (-) to sort descending. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_archived": true,
      "legal_entity_id": "string",
      "name": "Ava Chen",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `created_at` | date |  |
| `id` | number |  |
| `is_archived` | boolean |  |
| `legal_entity_id` | string |  |
| `name` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native RO App API, this operation is `GET /company/locations` (base URL `https://api.roapp.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

