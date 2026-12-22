# Acumatica: List Generic Inquiries

Lists Generic Inquiries exposed through OData in the connected Acumatica tenant.

```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-generic-inquiries/run', {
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
      "kind": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `kind` | string | OData resource kind. |
| `name` | string | Exact OData name for Search By Generic Inquiry. |
| `url` | string | Relative path in the tenant OData catalog. |

## Native endpoint

Through the native Acumatica API, this operation is `GET /t/{{credentials.tenant}}/api/odata/gi` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-generic-inquiries.md) for the provider-specific parameters and requirements.

