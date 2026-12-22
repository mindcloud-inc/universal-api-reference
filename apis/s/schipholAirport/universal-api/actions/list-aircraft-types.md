# Schiphol Airport: List Aircraft Types

Retrieves aircraft types from Schiphol Airport.

```
POST https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-aircraft-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Schiphol Airport `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-aircraft-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-aircraft-types/run', {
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
| `iataMain` | string | no | Three-character IATA main aircraft type code. |
| `iataSub` | string | no | Three-character IATA sub aircraft type code. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Result page number, starting at 0. Default: `0`. |
| `sort` | string | no | Sort expression using iataMain, iataSub, longDescription, or shortDescription. Default: `+iataMain`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "iataMain": "string",
      "iataSub": "string",
      "longDescription": "string",
      "shortDescription": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `iataMain` | string |  |
| `iataSub` | string |  |
| `longDescription` | string |  |
| `shortDescription` | string |  |

## Native endpoint

Through the native Schiphol Airport API, this operation is `GET /aircrafttypes` (base URL `https://api.schiphol.nl/public-flights`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-aircraft-types.md) for the provider-specific parameters and requirements.

