# Databricks: List Workspaces

Retrieves workspaces from the Databricks account.

```
POST https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Databricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/databricks/actions/list-workspaces/run', {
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
      "account_id": "string",
      "aws_region": "string",
      "compute_mode": "string",
      "creation_time": 1,
      "deployment_name": "Ava Chen",
      "identity_federation_info": {},
      "is_no_public_ip_enabled": true,
      "pricing_tier": "string",
      "workspace_fqdn": "string",
      "workspace_id": 1,
      "workspace_info": {},
      "workspace_name": "Ava Chen",
      "workspace_status": "string",
      "workspace_status_message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | string |  |
| `aws_region` | string |  |
| `compute_mode` | string |  |
| `creation_time` | number |  |
| `deployment_name` | string |  |
| `identity_federation_info` | object |  |
| `is_no_public_ip_enabled` | boolean |  |
| `pricing_tier` | string |  |
| `workspace_fqdn` | string |  |
| `workspace_id` | number |  |
| `workspace_info` | object |  |
| `workspace_name` | string |  |
| `workspace_status` | string |  |
| `workspace_status_message` | string |  |

## Native endpoint

Through the native Databricks API, this operation is `GET /api/2.0/accounts/{{credentials.accountId}}/workspaces` (base URL `https://accounts.cloud.databricks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

