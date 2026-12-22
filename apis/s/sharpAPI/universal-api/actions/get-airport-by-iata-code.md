# SharpAPI: Get Airport By Iata Code

Retrieves an airport by IATA code from SharpAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/get-airport-by-iata-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SharpAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/get-airport-by-iata-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iata": "SIN"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sharpAPI/actions/get-airport-by-iata-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iata": "SIN"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `iata` | string | yes | IATA airport code. Example: `SIN`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "country": "string",
      "iata": "string",
      "icao": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | Airport city. |
| `country` | string | Airport country code. |
| `iata` | string | IATA airport code. |
| `icao` | string | ICAO airport code. |
| `id` | string | Airport identifier. |
| `name` | string | Airport name. |

## Native endpoint

Through the native SharpAPI API, this operation is `GET /airports/iata/:iata` (base URL `https://sharpapi.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-airport-by-iata-code.md) for the provider-specific parameters and requirements.

