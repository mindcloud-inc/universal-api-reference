# Shuffll: List Organizations

Retrieves organizations from Shuffll.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffll `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffll/actions/list-organizations/run', {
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
      "branding": {},
      "id": "string",
      "isAllowedToUseOrganization": true,
      "isDefaultForUser": true,
      "name": "Ava Chen",
      "userCount": 1,
      "workspaces": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branding` | object | Branding settings for the organization. |
| `id` | string | Organization identifier. |
| `isAllowedToUseOrganization` | boolean | Whether the user can use the organization. |
| `isDefaultForUser` | boolean | Whether this organization is the default for the user. |
| `name` | string | Organization name. |
| `userCount` | number | Number of users in the organization. |
| `workspaces` | array<object> | Workspaces available in the organization. |

## Native endpoint

Through the native Shuffll API, this operation is `GET /auth/organization/list` (base URL `https://api.shuffll.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organizations.md) for the provider-specific parameters and requirements.

