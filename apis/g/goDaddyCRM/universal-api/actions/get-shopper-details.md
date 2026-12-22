# GoDaddy CRM: Get Shopper Details

Retrieves shopper details from your GoDaddy account.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/get-shopper-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/get-shopper-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shopperId": "1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/get-shopper-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shopperId": "1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shopperId` | string | yes | Required shopper identifier to retrieve Example: `1234567890`. |
| `includes` | string<string> | no | Optional additional shopper properties to include Accepts multiple values as an array. Default: `customerId`. Example: `customerId`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `GET /v1/shoppers/:shopperId` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shopper-details.md) for the provider-specific parameters and requirements.

