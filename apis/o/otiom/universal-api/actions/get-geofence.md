# Otiom: Get Geofence

Retrieves a geofence from Otiom.

```
POST https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-geofence/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Otiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-geofence/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/otiom/actions/get-geofence/run', {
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
| `id` | number | yes | A unique integer value identifying this geo fence. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administrating": true,
      "id": 1,
      "name": "Ava Chen",
      "patient": 1,
      "patients": [
        1
      ],
      "points": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrating` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `patient` | number |  |
| `patients` | array<number> |  |
| `points` | array<array> |  |

## Native endpoint

Through the native Otiom API, this operation is `GET /api/geofences/:id/` (base URL `https://api.otiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-geofence.md) for the provider-specific parameters and requirements.

