# ServiceTitan: Update Payment Custom Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/new-action2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/new-action2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentId": "123456",
    "customFieldName": "VistaID",
    "customFieldValue": "1:2026-08-01T00:00:00:4257:1382"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/new-action2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentId": "123456",
      "customFieldName": "VistaID",
      "customFieldValue": "1:2026-08-01T00:00:00:4257:1382"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentId` | string | yes | Example: `123456`. |
| `customFieldName` | string | yes | Exact name of the ServiceTitan Payment custom field. For the United Mechanical production tenant, use Vista ID. Default: `Vista ID`. Example: `VistaID`. |
| `customFieldValue` | string | yes | Example: `1:2026-08-01T00:00:00:4257:1382`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `PATCH accounting/v2/tenant/{{credentials.tenant}}/payments/custom-fields` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/new-action2.md) for the provider-specific parameters and requirements.

