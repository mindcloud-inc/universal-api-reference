# LLMLayer: Search Website URLs

Finds website URLs in LLMLayer by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-website-urls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-website-urls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "search": "docs"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-website-urls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "search": "docs"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Website URL to map. Example: `https://example.com`. |
| `search` | string | yes | Term to match inside mapped website URLs. Example: `docs`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": 1,
      "links": [
        {}
      ],
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | number | LLMLayer request cost. |
| `links` | array<object> | Mapped website links. |
| `statusCode` | number | HTTP status code returned by the mapping request. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/map` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-website-urls.md) for the provider-specific parameters and requirements.

