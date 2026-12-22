# ServiceM8: Create Client



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/create-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceM8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/create-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/create-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Company name. |
| `website` | string | no | Website URL. |
| `address` | string | no | Primary address. |
| `addressStreet` | string | no | Street address. |
| `addressCity` | string | no | Address city. |
| `addressState` | string | no | Address state. |
| `addressPostcode` | string | no | Address postcode. |
| `addressCountry` | string | no | Address country. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billingAddress` | string | no | Billing address. |
| `billingAttention` | string | no | Billing attention line. |
| `paymentTerms` | string | no | Payment terms. |
| `abnNumber` | string | no | Australian Business Number. |
| `faxNumber` | string | no | Fax number. |
| `taxRateUuid` | string | no | Tax rate UUID. |
| `parentCompanyUuid` | string | no | Parent company UUID for site records. |
| `badges` | string | no | JSON array of badge UUIDs. |
| `uuid` | string | no | Optional record UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recordUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recordUuid` | string | UUID of the created client. |

## Native endpoint

Through the native ServiceM8 API, this operation is `POST /api_1.0/company.json` (base URL `https://api.servicem8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-client.md) for the provider-specific parameters and requirements.

