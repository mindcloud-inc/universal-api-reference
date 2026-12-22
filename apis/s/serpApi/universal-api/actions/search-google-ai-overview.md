# SerpApi: Search Google AI Overview

Retrieves Google AI Overview results from SerpApi.

```
POST https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google-ai-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SerpApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google-ai-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google-ai-overview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageToken` | string | yes | Google AI Overview page token from a prior Google results page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "link": "https://example.com",
      "snippet": "string",
      "source": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `link` | string |  |
| `snippet` | string |  |
| `source` | string |  |
| `title` | string |  |

## Native endpoint

Through the native SerpApi API, this operation is `GET /search.json` (base URL `https://serpapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-ai-overview.md) for the provider-specific parameters and requirements.

