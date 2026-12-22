# TikTok Shop: Search Cancellations



```
POST https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/search-cancellations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikTok Shop `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/search-cancellations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shopCipher": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/search-cancellations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shopCipher": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shopCipher` | string | yes |  |
| `cancelTypes` | list<string> | no | One of: `BUYER_CANCEL`, `CANCEL`. Accepts multiple values as an array. |
| `cancelStatus` | list<string> | no | One of: `CANCELLATION_REQUEST_CANCEL`, `CANCELLATION_REQUEST_COMPLETE`, `CANCELLATION_REQUEST_PENDING`, `CANCELLATION_REQUEST_SUCCESS`. Accepts multiple values as an array. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cancelIds[]` | array<string> | no |  |
| `orderIds[]` | array<string> | no |  |
| `buyerUserIds[]` | array<string> | no |  |
| `createTimeGe` | date | no |  |
| `createTimeLt` | date | no |  |
| `updateTimeGe` | date | no |  |
| `updateTimeLt` | date | no |  |
| `locale` | string | no | Default: `en-US`. |
| `sortField` | list<string> | no | One of: `create_time`, `update_time`. Default: `create_time`. |
| `sortOrder` | list<string> | no | One of: `ASC`, `DESC`. Default: `ASC`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TikTok Shop API returns.

## Native endpoint

Through the native TikTok Shop API, this operation is `POST /return_refund/202602/cancellations/search` (base URL `https://open-api.tiktokglobalshop.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-cancellations.md) for the provider-specific parameters and requirements.

