# Vaisala Xweather: Get Conditions Summary

Retrieves conditions summary data from Vaisala Xweather API.

```
POST https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-conditions-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vaisala Xweather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-conditions-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "seattle,wa",
    "from": "2026-03-25"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-conditions-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "seattle,wa",
      "from": "2026-03-25"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Location, station identifier, postal code, or latitude/longitude. Example: `seattle,wa`. |
| `from` | date | yes | Start date for the summary window in YYYY-MM-DD format. Example: `2026-03-25`. |
| `to` | date | no | End date for the summary window in YYYY-MM-DD format. Example: `2026-03-29`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loc": {},
      "periods": [
        {}
      ],
      "place": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `loc` | object |  |
| `periods` | array<object> |  |
| `place` | object |  |

## Native endpoint

Through the native Vaisala Xweather API, this operation is `GET /conditions/summary/:id` (base URL `https://data.api.xweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conditions-summary.md) for the provider-specific parameters and requirements.

