# eBay: Opt-Out of Program

This method opts the seller out of an eBay seller program. Refer to the Account API overview for information about available eBay seller programs.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/opt-out-of-program/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/opt-out-of-program/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/opt-out-of-program/run', {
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
| `programType` | list<string> | no | The Seller Program to opt-in to. One of: `OUT_OF_STOCK_CONTROL`, `PARTNER_MOTORS_DEALER`, `SELLING_POLICY_MANAGEMENT`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native eBay API returns.

## Native endpoint

Through the native eBay API, this operation is `POST sell/account/v1/program/opt_out` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/opt-out-of-program.md) for the provider-specific parameters and requirements.

