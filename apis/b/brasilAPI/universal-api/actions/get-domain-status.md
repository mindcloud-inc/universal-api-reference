# Brasil API: Get Domain Status

Retrieves a .br domain status from Brasil API.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-domain-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-domain-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-domain-status/run', {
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
| `domain` | string | yes | The .br domain to evaluate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expires-at": "string",
      "fqdn": "string",
      "hosts": [
        "string"
      ],
      "publication-status": "string",
      "reasons": [
        "string"
      ],
      "status": "string",
      "status_code": 1,
      "suggestions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expires-at` | string |  |
| `fqdn` | string |  |
| `hosts` | array<string> |  |
| `publication-status` | string |  |
| `reasons` | array<string> |  |
| `status` | string |  |
| `status_code` | number |  |
| `suggestions` | array<string> |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /registrobr/v1/{domain}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-status.md) for the provider-specific parameters and requirements.

