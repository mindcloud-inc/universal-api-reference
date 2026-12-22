# Rillion Prime Web Service: List Invoices Ready for Preliminary Recording ERP

List invoices ready for preliminary recording for one ERP.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-ready-for-preliminary-recording-erp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-ready-for-preliminary-recording-erp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "updateQueueStatus": "false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-invoices-ready-for-preliminary-recording-erp/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "updateQueueStatus": "false"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `erp` | string | no | ERP identifier configured in Rillion Prime. |
| `updateQueueStatus` | boolean | yes | When true, returned rows are marked as exported and leave the queue permanently. Keep false to read without consuming. Default: `false`. |
| `company` | list<string> | no | Company ID to scope the call. |
| `noOfRows` | string | no | Maximum number of rows to return. Leave empty for no limit. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rillion Prime Web Service API returns.

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-invoices-ready-for-preliminary-recording-erp.md) for the provider-specific parameters and requirements.

