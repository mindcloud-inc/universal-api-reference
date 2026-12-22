# Zoho Inventory: List Organizations

Retrieves organizations from Zoho Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/list-organizations/run', {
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
      "country": "string",
      "country_code": "string",
      "currency_code": "string",
      "email": "ava@example.com",
      "is_default_org": true,
      "is_org_active": true,
      "name": "Ava Chen",
      "org_joined_app_list": [
        "string"
      ],
      "organization_id": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `country_code` | string |  |
| `currency_code` | string |  |
| `email` | string |  |
| `is_default_org` | boolean |  |
| `is_org_active` | boolean |  |
| `name` | string |  |
| `org_joined_app_list` | array<string> |  |
| `organization_id` | string |  |
| `time_zone` | string |  |

## Native endpoint

Through the native Zoho Inventory API, this operation is `GET /organizations` (base URL `{{credentials.accessTokenRequest.api_domain}}/inventory/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organizations.md) for the provider-specific parameters and requirements.

