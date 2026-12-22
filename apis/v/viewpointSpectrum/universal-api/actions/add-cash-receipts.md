# Viewpoint Spectrum: Add Cash Receipts



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/add-cash-receipts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Spectrum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/add-cash-receipts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Company_Code": "string",
    "Customer_Code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/add-cash-receipts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Company_Code": "string",
      "Customer_Code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Company_Code` | string | yes |  |
| `Batch_Code` | string | no |  |
| `Customer_Code` | string | yes |  |
| `Transaction_Code` | string | no |  |
| `Reference_Number` | string | no |  |
| `Reference_Date` | string | no |  |
| `Transaction_Amount` | string | no |  |
| `ABA_Number` | string | no |  |
| `Invoice_Number` | string | no |  |
| `Invoice_Type` | string | no |  |
| `Payment_Amount` | string | no |  |
| `Discount_Taken` | string | no |  |
| `Cost_Center_Header` | string | no |  |
| `Overpayment_Flag` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Spectrum API returns.

## Native endpoint

Through the native Viewpoint Spectrum API, this operation is `POST /ws/AddCash_Receipts` (base URL `{{credentials.url}}:8482/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-cash-receipts.md) for the provider-specific parameters and requirements.

