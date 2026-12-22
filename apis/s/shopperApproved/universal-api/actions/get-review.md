# Shopper Approved: Get Review

Retrieves a review from Shopper Approved by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopper Approved `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reviewId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/get-review/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reviewId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reviewId` | string | yes | The review ID or order ID. Example: `12345`. |
| `removed` | number | no | Whether to include removed reviews. Example: `1`. |
| `fullName` | number | no | Whether to include the reviewer's full last name. Example: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Shopper Approved API returns.

## Native endpoint

Through the native Shopper Approved API, this operation is `GET /reviews/:siteid/:reviewid` (base URL `https://api.shopperapproved.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-review.md) for the provider-specific parameters and requirements.

