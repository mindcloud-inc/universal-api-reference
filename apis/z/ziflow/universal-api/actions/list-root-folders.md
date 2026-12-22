# Ziflow: List Root Folders

Retrieves root folders from your Ziflow account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-root-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-root-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/list-root-folders/run', {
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
      "archived": true,
      "folder_link": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "owner": {
        "blocked": true,
        "company": "string",
        "email": "ava@example.com",
        "first_name": "Ava",
        "id": "string",
        "language": "string",
        "last_name": "Chen",
        "phone": "string",
        "proofing_defaults": {
          "comment": true,
          "decision": true,
          "manage": true,
          "notification": "string",
          "share": true,
          "view": true
        },
        "roles": [
          "string"
        ],
        "tenant": {
          "company_name": "Ava Chen",
          "subdomain": "string",
          "tenant_id": "string"
        },
        "timezone": "string",
        "type": "string",
        "verified": true
      },
      "parent_folder_id": "string",
      "private": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `folder_link` | string |  |
| `id` | string |  |
| `name` | string |  |
| `owner.blocked` | boolean |  |
| `owner.company` | string |  |
| `owner.email` | string |  |
| `owner.first_name` | string |  |
| `owner.id` | string |  |
| `owner.language` | string |  |
| `owner.last_name` | string |  |
| `owner.phone` | string |  |
| `owner.proofing_defaults.comment` | boolean |  |
| `owner.proofing_defaults.decision` | boolean |  |
| `owner.proofing_defaults.manage` | boolean |  |
| `owner.proofing_defaults.notification` | string |  |
| `owner.proofing_defaults.share` | boolean |  |
| `owner.proofing_defaults.view` | boolean |  |
| `owner.roles[]` | string |  |
| `owner.tenant.company_name` | string |  |
| `owner.tenant.subdomain` | string |  |
| `owner.tenant.tenant_id` | string |  |
| `owner.timezone` | string |  |
| `owner.type` | string |  |
| `owner.verified` | boolean |  |
| `parent_folder_id` | string |  |
| `private` | boolean |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /folders` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-root-folders.md) for the provider-specific parameters and requirements.

