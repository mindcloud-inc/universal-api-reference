# Otiom: List Tracks

Retrieves tracks from Otiom.

```
POST https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-tracks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Otiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-tracks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/otiom/actions/list-tracks/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "otiom_tag": {
        "id": 1,
        "mac_address": "string",
        "name": "Ava Chen"
      },
      "patient": 1,
      "points": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `otiom_tag.id` | number |  |
| `otiom_tag.mac_address` | string |  |
| `otiom_tag.name` | string |  |
| `patient` | number |  |
| `points` | array |  |

## Native endpoint

Through the native Otiom API, this operation is `GET /api/track/` (base URL `https://api.otiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tracks.md) for the provider-specific parameters and requirements.

