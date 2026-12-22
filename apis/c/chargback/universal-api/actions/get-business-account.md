# Chargback: Get Business Account



```
POST https://connect.mindcloud.co/v2/universal/apps/chargback/actions/get-business-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/get-business-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "external_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargback/actions/get-business-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "external_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `external_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base_currency": "string",
      "created": "string",
      "external_id": "string",
      "is_active": true,
      "is_demo": true,
      "name": "Ava Chen",
      "updated": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_currency` | string | Base currency for the business account. |
| `created` | string | Business account creation timestamp. |
| `external_id` | string | Chargeback business-account external identifier. |
| `is_active` | boolean | Whether the business account is active. |
| `is_demo` | boolean | Whether the business account is demo data. |
| `name` | string | Business account name. |
| `updated` | string | Business account last update timestamp. |
| `url` | string | Business account website URL. |

## Native endpoint

Through the native Chargback API, this operation is `GET /api/public/v1/business_accounts/:external_id/` (base URL `https://api.chargeback.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business-account.md) for the provider-specific parameters and requirements.

