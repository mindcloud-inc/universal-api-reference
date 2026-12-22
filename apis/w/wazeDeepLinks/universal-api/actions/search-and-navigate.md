# Waze Deep Links: Search And Navigate

Generates a Waze navigation URL from a search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-and-navigate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Waze Deep Links `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-and-navigate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "66 Acacia Avenue"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-and-navigate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "66 Acacia Avenue"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Address or place to search in Waze. Example: `66 Acacia Avenue`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ll` | string | no | Optional latitude and longitude as lat,lng. Example: `45.6906304,-120.810983`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | Generated Waze deep link URL. |

## Native endpoint

Through the native Waze Deep Links API, this operation is `GET https://waze.com/ul` (base URL `https://waze.com/ul`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-and-navigate.md) for the provider-specific parameters and requirements.

