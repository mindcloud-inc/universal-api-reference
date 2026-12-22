# BunnyCDN: Get Billing Summary Document

Retrieves a BunnyCDN billing summary PDF.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-billing-summary-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-billing-summary-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billingRecordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/get-billing-summary-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "billingRecordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billingRecordId` | string | yes | The Bunny billing summary record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Raw PDF response body or empty body from Bunny billing summary document endpoint. |

## Native endpoint

Through the native BunnyCDN API, this operation is `GET /billing/summary/:billingRecordId/pdf` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing-summary-document.md) for the provider-specific parameters and requirements.

