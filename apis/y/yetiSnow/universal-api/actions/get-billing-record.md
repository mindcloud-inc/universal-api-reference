# Yeti Snow: Get Billing Record



```
POST https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-billing-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yeti Snow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-billing-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-billing-record/run', {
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
| `billingRecordId` | string | no | Billing record identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "due_date": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "status": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `due_date` | date | Billing due date. |
| `id` | string | Billing record identifier. |
| `status` | string | Billing record status. |
| `value` | number | Billing amount. |

## Native endpoint

Through the native Yeti Snow API, this operation is `GET report/billing/show` (base URL `https://sandbox_api.yetisoftware.com/api/en/public_access/1715`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing-record.md) for the provider-specific parameters and requirements.

