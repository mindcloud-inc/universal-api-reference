# STAPI: Get Performer



```
POST https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-performer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-performer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-performer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Performer unique ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "performer": {
        "birthName": "Ava Chen",
        "dateOfBirth": "string",
        "gender": "string",
        "name": "Ava Chen",
        "placeOfBirth": "string",
        "uid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `performer` | object |  |
| `performer.birthName` | string |  |
| `performer.dateOfBirth` | string |  |
| `performer.gender` | string |  |
| `performer.name` | string |  |
| `performer.placeOfBirth` | string |  |
| `performer.uid` | string |  |

## Native endpoint

Through the native STAPI API, this operation is `GET /v2/rest/performer` (base URL `https://stapi.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-performer.md) for the provider-specific parameters and requirements.

