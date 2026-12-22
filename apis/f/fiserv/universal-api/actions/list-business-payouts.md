# Fiserv: List Business Payouts

Retrieves payouts for a business from Fiserv.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiserv/actions/list-business-payouts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiserv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiserv/actions/list-business-payouts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "xBusinessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiserv/actions/list-business-payouts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "xBusinessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endingBefore` | string | no | Cursor ID to end before. |
| `startingAfter` | string | no | Cursor ID to start after. |
| `xBusinessId` | string | yes | Business ID required in the x-business-id header. |
| `limit` | number | no | Maximum number of business payouts to return. Official max is 50. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Fiserv API returns.

## Native endpoint

Through the native Fiserv API, this operation is `GET /businesses/payouts` (base URL `https://bankinghub-cert.fiservapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-payouts.md) for the provider-specific parameters and requirements.

