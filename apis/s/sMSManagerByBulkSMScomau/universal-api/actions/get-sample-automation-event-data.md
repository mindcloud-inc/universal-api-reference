# SMS Manager by BulkSMS.com.au: Get Sample Automation Event Data



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSManagerByBulkSMScomau/actions/get-sample-automation-event-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Manager by BulkSMS.com.au `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSManagerByBulkSMScomau/actions/get-sample-automation-event-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventType": "dlr"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSManagerByBulkSMScomau/actions/get-sample-automation-event-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventType": "dlr"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventType` | string | yes | Automation event type to fetch sample data for. One of: `dlr`, `mms_mo`, `sms_mo`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMS Manager by BulkSMS.com.au API returns.

## Native endpoint

Through the native SMS Manager by BulkSMS.com.au API, this operation is `GET /automations/samples/:event_type` (base URL `https://smsmanager.com.au/v2/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sample-automation-event-data.md) for the provider-specific parameters and requirements.

