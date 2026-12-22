# ScrapeOps: List Ebay Feedback

Retrieves eBay feedback from ScrapeOps.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-ebay-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeOps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-ebay-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeOps/actions/list-ebay-feedback/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | Full eBay seller profile URL whose feedback to list. |
| `username` | string | no | eBay seller username whose feedback to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "item_id": "string",
      "item_link": "https://example.com",
      "item_name": "Ava Chen",
      "price": "string",
      "rating": "string",
      "user": "string",
      "user_score": 1,
      "when": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string | Feedback comment. |
| `item_id` | string | Item ID. |
| `item_link` | string | Item link. |
| `item_name` | string | Item name. |
| `price` | string | Item price text. |
| `rating` | string | Feedback rating. |
| `user` | string | Feedback user. |
| `user_score` | number | Feedback user score. |
| `when` | string | Relative feedback time. |

## Native endpoint

Through the native ScrapeOps API, this operation is `GET https://proxy.scrapeops.io/v1/structured-data/ebay/feedback` (base URL `http://headers.scrapeops.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ebay-feedback.md) for the provider-specific parameters and requirements.

