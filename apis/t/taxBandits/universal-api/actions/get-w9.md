# TaxBandits: Get W-9

Retrieves a W-9 from TaxBandits.

```
POST https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/get-w9/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaxBandits `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/get-w9/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taxBandits/actions/get-w9/run', {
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
| `businessId` | string | no | Business identifier. |
| `email` | string | no | Payee email. |
| `payeeRef` | string | no | Payee reference. |
| `tin` | string | no | Business EIN or SSN. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        {}
      ],
      "FormW9": {},
      "PayeeRef": "string",
      "SubmissionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Errors` | array<object> |  |
| `FormW9` | object |  |
| `PayeeRef` | string |  |
| `SubmissionId` | string |  |

## Native endpoint

Through the native TaxBandits API, this operation is `GET FormW9/Get` (base URL `https://testapi.taxbandits.com/v1.7.3/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-w9.md) for the provider-specific parameters and requirements.

