# Loop & Tie: Create Gift

Creates a new gift in Loop & Tie.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopTie/actions/create-gift/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loop & Tie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopTie/actions/create-gift/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopTie/actions/create-gift/run', {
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
| `giftCollection` | string | no | Collection name, such as $50. |
| `giftCollectionId` | string | no | Collection to gift. |
| `giftDeliveryMethod` | string | no | Delivery method, such as link or email. |
| `giftEmail` | string | no | Recipient email address. |
| `giftFrom` | string | no | Sender name shown to the recipient. |
| `giftFromName` | string | no | Sender display name. |
| `giftMessage` | string | no | Gift message. |
| `giftName` | string | no | Recipient display name. |
| `teamId` | string | no | The Loop & Tie team ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "included": [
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
| `data` | object | The created gift record. |
| `included` | array<object> | Related sender, collection, logo, and design records. |

## Native endpoint

Through the native Loop & Tie API, this operation is `POST /teams/:teamId/gifts` (base URL `https://api.loopandtie.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-gift.md) for the provider-specific parameters and requirements.

