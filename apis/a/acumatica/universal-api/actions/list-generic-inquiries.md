# Acumatica: List Generic Inquiries

Lists Generic Inquiries exposed through OData in the connected Acumatica tenant.

```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiries
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiries?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-generic-inquiries?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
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

