# SimpleKPI: Get KPI Entry

Retrieves a KPI entry from SimpleKPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-kpi-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleKPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-kpi-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-kpi-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | SimpleKPI KPI entry ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual": 1,
      "addToActual": true,
      "created_at": "string",
      "email": "ava@example.com",
      "entry_date": "string",
      "id": 1,
      "kpi_id": 1,
      "notes": "string",
      "setActual": true,
      "setNotes": true,
      "setTarget": true,
      "target": "string",
      "updated_at": "string",
      "user_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actual` | number |  |
| `addToActual` | boolean |  |
| `created_at` | string |  |
| `email` | string |  |
| `entry_date` | string |  |
| `id` | number |  |
| `kpi_id` | number |  |
| `notes` | string |  |
| `setActual` | boolean |  |
| `setNotes` | boolean |  |
| `setTarget` | boolean |  |
| `target` | string |  |
| `updated_at` | string |  |
| `user_id` | number |  |

## Native endpoint

Through the native SimpleKPI API, this operation is `GET kpientries/:id` (base URL `https://{{credentials.subdomain}}.simplekpi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-kpi-entry.md) for the provider-specific parameters and requirements.

