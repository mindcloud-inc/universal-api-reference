# Schiphol Airport: Get Airline

Retrieves an airline from Schiphol Airport by IATA or ICAO code.

```
POST https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/get-airline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Schiphol Airport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/get-airline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "airline": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/get-airline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "airline": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `airline` | string | yes | IATA or ICAO airline code, such as KL or KLM. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "iata": "string",
      "icao": "string",
      "nvls": 1,
      "publicName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `iata` | string |  |
| `icao` | string |  |
| `nvls` | number |  |
| `publicName` | string |  |

## Native endpoint

Through the native Schiphol Airport API, this operation is `GET /airlines/:airline` (base URL `https://api.schiphol.nl/public-flights`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-airline.md) for the provider-specific parameters and requirements.

