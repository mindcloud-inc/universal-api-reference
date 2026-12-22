# Invoice.xhub: Get Czech Republic Formats



```
POST https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/get-czech-republic-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice.xhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/get-czech-republic-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoicexhub/actions/get-czech-republic-formats/run', {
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
      "code": "string",
      "formats": [
        "string"
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `formats` | array<string> |  |
| `name` | string |  |

## Native endpoint

Through the native Invoice.xhub API, this operation is `GET /api/v1/invoice/CZ/formats` (base URL `https://service.invoice-api.xhub.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-czech-republic-formats.md) for the provider-specific parameters and requirements.

