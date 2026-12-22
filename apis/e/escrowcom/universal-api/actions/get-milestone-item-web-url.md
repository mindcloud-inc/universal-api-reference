# Escrow.com: Get Milestone Item Web URL

Retrieves a milestone item web URL from Escrow.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-milestone-item-web-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Escrow.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-milestone-item-web-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": 1,
    "itemId": 1,
    "action": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-milestone-item-web-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": 1,
      "itemId": 1,
      "action": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | number | yes | The Escrow.com transaction ID. |
| `itemId` | number | yes | The milestone item ID. |
| `action` | string | yes | Web action to perform on this milestone item. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asCustomer` | string | no | Escrow.com customer email to send as the As-Customer header when acting as a partner on behalf of a party. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "landingPage": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `landingPage` | string | Escrow.com hosted page URL for the milestone item action. |

## Native endpoint

Through the native Escrow.com API, this operation is `GET /transaction/:transaction_id/item/:item_id/web_link/:action` (base URL `https://api.escrow-sandbox.com/2017-09-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-milestone-item-web-url.md) for the provider-specific parameters and requirements.

