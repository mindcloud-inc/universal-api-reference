# Schiphol Airport: List Flight IDs

Retrieves flight IDs from Schiphol Airport by datetime range.

```
POST https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-flight-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Schiphol Airport `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-flight-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDateTime": "string",
    "toDateTime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-flight-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDateTime": "string",
      "toDateTime": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDateTime` | string | yes | Start of the scheduleDateTime range, formatted yyyy-MM-ddTHH:mm:ss. |
| `toDateTime` | string | yes | End of the scheduleDateTime range, formatted yyyy-MM-ddTHH:mm:ss. Maximum range is three days. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Schiphol flight ID |

## Native endpoint

Through the native Schiphol Airport API, this operation is `GET /flights/ids` (base URL `https://api.schiphol.nl/public-flights`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-flight-ids.md) for the provider-specific parameters and requirements.

