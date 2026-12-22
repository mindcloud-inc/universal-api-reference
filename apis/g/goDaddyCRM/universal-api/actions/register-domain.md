# GoDaddy CRM: Register Domain

Registers a domain for a GoDaddy customer.

```
POST https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/register-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoDaddy CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/register-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "domain": "string",
    "consent": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goDaddyCRM/actions/register-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string",
      "domain": "string",
      "consent": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | The Customer identifier. Use the shopper ID unless you are operating on behalf of a reseller subaccount. |
| `domain` | string | yes | The domain name to register. |
| `consent` | object | yes | Consent details including agreedAt, agreedBy, and agreementKeys. |
| `renewAuto` | boolean | no | Whether the domain should automatically renew. |
| `privacy` | boolean | no | Whether privacy should be enabled. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `period` | number | no | Registration period in years. |
| `nameServers[]` | array<string> | no | Custom name servers for the new domain. |
| `contacts` | object | no | Registrant and related contact objects when required by the TLD schema. |
| `metadata` | object | no | Additional metadata supported by the registration schema. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GoDaddy CRM API returns.

## Native endpoint

Through the native GoDaddy CRM API, this operation is `POST /v2/customers/:customerId/domains/register` (base URL `https://api.godaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/register-domain.md) for the provider-specific parameters and requirements.

