# Files.com: Get Group

Finds a group in Files.com by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Files.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric group ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admin_ids": "string",
      "allowed_ips": "string",
      "dav_permission": true,
      "ftp_permission": true,
      "id": 1,
      "name": "Ava Chen",
      "restapi_permission": true,
      "sftp_permission": true,
      "user_ids": "string",
      "usernames": "Ava Chen",
      "workspace_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin_ids` | string |  |
| `allowed_ips` | string |  |
| `dav_permission` | boolean |  |
| `ftp_permission` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `restapi_permission` | boolean |  |
| `sftp_permission` | boolean |  |
| `user_ids` | string |  |
| `usernames` | string |  |
| `workspace_id` | number |  |

## Native endpoint

Through the native Files.com API, this operation is `GET /groups/:id` (base URL `{{credentials.siteUrl}}/api/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

