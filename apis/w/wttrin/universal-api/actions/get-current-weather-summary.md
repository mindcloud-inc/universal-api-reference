# wttr.in: Get Current Weather Summary

Retrieves the current weather summary from wttr.in.

```
POST https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-current-weather-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a wttr.in `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-current-weather-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": "London"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wttrin/actions/get-current-weather-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": "London"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | yes | City, airport code, domain, postal code, GPS coordinates, or supported wttr.in location expression. Example: `London`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | UTF-8 byte values for the concise weather summary. |
| `type` | string | Runtime buffer marker for the raw text response. |

## Native endpoint

Through the native wttr.in API, this operation is `GET /[:location]` (base URL `https://wttr.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-weather-summary.md) for the provider-specific parameters and requirements.

