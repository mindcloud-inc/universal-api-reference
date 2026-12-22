# Recommand: Verify Document Support

Verifies document support for a Recommand recipient.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-document-support/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-document-support/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documenttype": "string",
    "peppoladdress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-document-support/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documenttype": "string",
      "peppoladdress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documenttype` | string | yes | The document type to verify. You can use a full document type ID, or the simplified versions (e.g. "invoice", "creditNote", "selfBillingInvoice", "selfBillingCreditNote", ...). |
| `peppoladdress` | string | yes | The Peppol address of the recipient to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "certificateExpiry": "string",
      "isValid": true,
      "serviceEndpoint": "string",
      "serviceProvider": "string",
      "smpUrl": "https://example.com",
      "success": true,
      "technicalContact": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `certificateExpiry` | string |  |
| `isValid` | boolean |  |
| `serviceEndpoint` | string |  |
| `serviceProvider` | string |  |
| `smpUrl` | string |  |
| `success` | boolean |  |
| `technicalContact` | string |  |

## Native endpoint

Through the native Recommand API, this operation is `POST /api/v1/verify-document-support` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-document-support.md) for the provider-specific parameters and requirements.

