# Gift Up: Update Gift Card



```
POST https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-gift-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gift Up `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-gift-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "UQEZL",
    "operations[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-gift-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "UQEZL",
      "operations[]": [{}],
      "operations[]": [{}],
      "operations[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | Example: `UQEZL`. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the gift card. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the gift card. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the gift card. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gift Up API returns.

## Native endpoint

Through the native Gift Up API, this operation is `PATCH /gift-cards/:code` (base URL `https://api.giftup.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-gift-card.md) for the provider-specific parameters and requirements.

