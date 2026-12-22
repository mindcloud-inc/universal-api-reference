# Scrape do: Get Google trending now

Retrieves Google trending searches with Scrape do.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trending-now/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape do `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trending-now/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "geo": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-google-trending-now/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "geo": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `geo` | string | yes | Country code for Google Trending Now. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "search_parameters": {},
      "trends": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `search_parameters` | object | Echo of trending-now request parameters. |
| `trends` | array<object> | Real-time trending topic entries. |

## Native endpoint

Through the native Scrape do API, this operation is `GET /plugin/google/trending` (base URL `https://api.scrape.do`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-trending-now.md) for the provider-specific parameters and requirements.

