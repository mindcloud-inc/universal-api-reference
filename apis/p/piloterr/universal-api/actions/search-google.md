# Piloterr: Search Google



```
POST https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/search-google/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Piloterr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/search-google/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/search-google/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gl` | string | no | Two-letter Google country code. |
| `hl` | string | no | Two-letter Google language code. |
| `query` | string | yes | Google search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organicResults": {
        "link": "https://example.com",
        "title": "string"
      },
      "searchInformation": {
        "totalResults": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organicResults.link` | string |  |
| `organicResults.title` | string |  |
| `searchInformation.totalResults` | string |  |

## Native endpoint

Through the native Piloterr API, this operation is `GET /google/search` (base URL `https://api.piloterr.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google.md) for the provider-specific parameters and requirements.

