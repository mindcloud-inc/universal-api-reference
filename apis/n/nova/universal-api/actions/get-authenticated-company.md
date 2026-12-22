# Nova: Get Authenticated Company



```
POST https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nova `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run', {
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
      "company_id": 1,
      "company_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | number | Authenticated Nova company identifier. |
| `company_name` | string | Authenticated Nova company name. |

## Native endpoint

Through the native Nova API, this operation is `GET /admin/api/auth` (base URL `https://app.n0va.com/v1/la`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authenticated-company.md) for the provider-specific parameters and requirements.

