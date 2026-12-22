# Fiddle: List Measurement Units

Retrieves measurement unit records from Fiddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-measurement-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-measurement-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-measurement-units/run', {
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
      "measurementUnits": [
        {
          "abbreviation": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "name": "Ava Chen",
          "unitType": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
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
| `measurementUnits` | array<object> |  |
| `measurementUnits[].abbreviation` | string |  |
| `measurementUnits[].createdAt` | date |  |
| `measurementUnits[].id` | string |  |
| `measurementUnits[].name` | string |  |
| `measurementUnits[].unitType` | string |  |
| `measurementUnits[].updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /measurement-units` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-measurement-units.md) for the provider-specific parameters and requirements.

