# D7 Messaging: Get SMS Pricing

Retrieves SMS pricing from D7 Messaging.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Messaging `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-sms-pricing/run', {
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
| `countryIso` | string | no | Optional ISO alpha-2 country code to return pricing for a single country. Leave empty to fetch pricing for all countries. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native D7 Messaging API returns.

## Native endpoint

Through the native D7 Messaging API, this operation is `GET /messages/v1/sms/pricing` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-pricing.md) for the provider-specific parameters and requirements.

