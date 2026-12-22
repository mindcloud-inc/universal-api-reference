# B2B Wave: List VAT Rules

Retrieves VAT rules from B2B Wave.

```
POST https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-vat-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a B2B Wave `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-vat-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-vat-rules/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "integration_ref": "string",
      "vat_class": {},
      "vat_group": {},
      "vat_rate": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `integration_ref` | string |  |
| `vat_class` | object |  |
| `vat_group` | object |  |
| `vat_rate` | object |  |

## Native endpoint

Through the native B2B Wave API, this operation is `GET /vat_rules` (base URL `{{credentials.storeUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vat-rules.md) for the provider-specific parameters and requirements.

