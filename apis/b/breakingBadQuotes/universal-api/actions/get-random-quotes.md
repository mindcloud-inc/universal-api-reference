# Breaking Bad Quotes: Get Random Quotes



```
POST https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quotes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Breaking Bad Quotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quotes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/breakingBadQuotes/actions/get-random-quotes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "count": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | yes | Positive whole-number count of unique random quotes. The current first-party corpus caps requests at 174 quotes. |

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

Through the native Breaking Bad Quotes API, this operation is `GET /v1/quotes/:count` (base URL `https://api.breakingbadquotes.xyz`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-quotes.md) for the provider-specific parameters and requirements.

