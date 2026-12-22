# DNSFilter: Get Block Page



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-block-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-block-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-block-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Block page ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_email_addr": "ava@example.com",
      "block_logo_uuid": "string",
      "block_org_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "organization_id": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_email_addr` | string |  |
| `block_logo_uuid` | string |  |
| `block_org_name` | string |  |
| `created_at` | date |  |
| `name` | string |  |
| `organization_id` | number |  |
| `updated_at` | date |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/block_pages/:id` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-block-page.md) for the provider-specific parameters and requirements.

