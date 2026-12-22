# Breaking Bad Quotes: Get Random Quote



```
POST https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Breaking Bad Quotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quote/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "quote": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | Quote author as supplied by the provider. |
| `quote` | string | Quote text as supplied by the provider. |

## Native endpoint

Through the native Breaking Bad Quotes API, this operation is `GET /v1/quotes` (base URL `https://api.breakingbadquotes.xyz`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-quote.md) for the provider-specific parameters and requirements.

