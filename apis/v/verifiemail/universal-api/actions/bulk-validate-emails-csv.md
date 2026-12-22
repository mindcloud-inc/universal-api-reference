# verifi.email: Bulk Validate Emails CSV

Retrieves bulk email validation results from verifi.email using the emails query parameter.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifiemail/actions/bulk-validate-emails-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a verifi.email `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifiemail/actions/bulk-validate-emails-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifiemail/actions/bulk-validate-emails-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails` | string | yes | Comma-separated email addresses to validate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": {
        "disposable": true,
        "mx": {
          "provider": "string",
          "records": [
            "string"
          ]
        },
        "rfcCompliant": true,
        "spoofFree": true,
        "validMxRecord": true
      },
      "email": "ava@example.com",
      "valid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details.disposable` | boolean | Whether the address belongs to a disposable provider. |
| `details.mx.provider` | string | Detected mail provider for the domain. |
| `details.mx.records` | array<string> | Resolved MX records for the domain. |
| `details.rfcCompliant` | boolean | Whether the address matches RFC syntax rules. |
| `details.spoofFree` | boolean | Whether the address appears resistant to spoofing checks. |
| `details.validMxRecord` | boolean | Whether the domain has valid MX records. |
| `email` | string | Email address that was checked. |
| `valid` | boolean | Whether the address appears valid and deliverable. |

## Native endpoint

Through the native verifi.email API, this operation is `GET /v1/bulk/check` (base URL `https://api.verifi.email`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-validate-emails-csv.md) for the provider-specific parameters and requirements.

