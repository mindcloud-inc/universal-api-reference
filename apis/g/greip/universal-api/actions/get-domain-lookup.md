# Greip - Fraud Prevention: Get Domain Lookup

Retrieves domain lookup data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-domain-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-domain-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-domain-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The fully qualified domain name to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "is_bimi": true,
      "is_dangerous": true,
      "is_dkim": true,
      "is_dmarc": true,
      "is_mx": true,
      "is_new": true,
      "is_spf": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `is_bimi` | boolean |  |
| `is_dangerous` | boolean |  |
| `is_dkim` | boolean |  |
| `is_dmarc` | boolean |  |
| `is_mx` | boolean |  |
| `is_new` | boolean |  |
| `is_spf` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /lookup/domain` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-lookup.md) for the provider-specific parameters and requirements.

