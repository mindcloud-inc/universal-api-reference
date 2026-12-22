# eBay: List Selling Policies

Retrieve a specific list of selling policies (i.e. fulfillment, payment & return policies)

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-selling-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-selling-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "marketplaceId": "string",
    "policy": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-selling-policies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "marketplaceId": "string",
      "policy": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `marketplaceId` | string | yes | The eBay marketplace_id to retrieve the specified policies from. |
| `policy` | list<string> | yes | Specify which list of policies to retrieve. Accepted values are: payment, return, fulfillment, custom. |
| `policyTypes` | string<string> | no | (optional) parameter to be used only when retrieving "Custom" policies. Omitting this query parameter from a Custom Policies request will return all custom policies of all policy types. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native eBay API returns.

## Native endpoint

Through the native eBay API, this operation is `GET sell/account/v1/:policy/` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-selling-policies.md) for the provider-specific parameters and requirements.

