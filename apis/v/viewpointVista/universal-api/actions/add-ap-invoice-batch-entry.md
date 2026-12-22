# Viewpoint Vista: Add AP Invoice Batch Entry



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ap-invoice-batch-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ap-invoice-batch-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Co": 1,
    "Mth": "2026-09-01",
    "BatchId": 1,
    "Vendor": 1,
    "APRef": "string",
    "InvDate": "2026-09-01",
    "LineItems[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ap-invoice-batch-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Co": 1,
      "Mth": "2026-09-01",
      "BatchId": 1,
      "Vendor": 1,
      "APRef": "string",
      "InvDate": "2026-09-01",
      "LineItems[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Co` | number | yes | AP company. Allowed range: 1 to 255. |
| `Mth` | string | yes | Invoice batch posting month. Format: YYYY-MM-01. Example: `2026-09-01`. |
| `BatchId` | number | yes | Invoice batch ID. Key to ap/inv_batches(Co, Mth, BatchId). |
| `Vendor` | number | yes | Vendor ID. The vendor group defaults from Co. |
| `APRef` | string | yes | Invoice number. Maximum 30 characters. |
| `Description` | string | no | Optional invoice description. Maximum 30 characters. |
| `InvDate` | string | yes | Invoice date. Format: YYYY-MM-DD. Example: `2026-09-01`. |
| `Notes` | string | no | Optional invoice notes. |
| `LineItems[]` | array<object> | yes | Required array with at least one AP line item object. Each item must use one supported Trimble LineType (1 through 8) and its documented fields. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `DiscDate` | string | no | Optional discount date. Format: YYYY-MM-DD. Example: `2026-09-01`. |
| `DueDate` | string | no | Optional due date. Defaults from the vendor's payment terms when omitted. Format: YYYY-MM-DD. Example: `2026-09-01`. |
| `InvTotal` | string | no | Optional invoice total. When omitted, Trimble calculates it from the line items. |
| `paymentOverride` | object | no | Optional payment override object. Use the documented PaymentOverride fields. |
| `addressOverride` | object | no | Optional address override object. Use the documented AddressOverride fields. |
| `__custom_fields` | object | no | Optional Vista user-defined fields, keyed by the Vista field name. |
| `disableValidation` | boolean | no | Optional. Disables Vista validations for this request. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/{{credentials.subscriberCode}}/vista/ap/2/data/inv_batch_entries/actions/add` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-ap-invoice-batch-entry.md) for the provider-specific parameters and requirements.

