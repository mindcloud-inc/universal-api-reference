# EbulkSMS: Get WhatsApp Delivery Reports

Retrieves WhatsApp delivery reports from EbulkSMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-whatsapp-delivery-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EbulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-whatsapp-delivery-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-whatsapp-delivery-reports/run', {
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
| `uniqueId` | string | no | Optional message ID to fetch delivery status for a specific WhatsApp message. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EbulkSMS API returns.

## Native endpoint

Through the native EbulkSMS API, this operation is `GET /getwadlr.json` (base URL `https://api.ebulksms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whatsapp-delivery-reports.md) for the provider-specific parameters and requirements.

