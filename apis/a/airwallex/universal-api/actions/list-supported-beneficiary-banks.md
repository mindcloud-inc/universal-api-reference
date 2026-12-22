# Airwallex: List Supported Beneficiary Banks

Retrieves supported beneficiary banks from Airwallex.

```
POST https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-supported-beneficiary-banks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airwallex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-supported-beneficiary-banks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bankCountryCode": "string",
    "accountCurrency": "string",
    "transferMethod": "string",
    "entityType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-supported-beneficiary-banks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bankCountryCode": "string",
      "accountCurrency": "string",
      "transferMethod": "string",
      "entityType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bankCountryCode` | string | yes | The beneficiary bank country code, such as US. |
| `keyword` | string | no | Search keyword for supported financial institutions, minimum 3 characters. |
| `accountCurrency` | string | yes | The beneficiary account currency, such as USD. |
| `transferMethod` | string | yes | The payout transfer method, such as LOCAL or SWIFT. |
| `entityType` | string | yes | The beneficiary entity type, such as PERSONAL or COMPANY. |
| `localClearingSystem` | string | no | Optional local clearing system, such as ACH. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string | Human-readable beneficiary bank name. |
| `value` | string | Provider bank identifier or routing code value. |

## Native endpoint

Through the native Airwallex API, this operation is `GET /api/v1/beneficiary_form_schemas/supported_financial_institutions` (base URL `https://api-demo.airwallex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-beneficiary-banks.md) for the provider-specific parameters and requirements.

