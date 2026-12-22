# Typeform: List Account Workspaces



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-account-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-account-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/list-account-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Typeform account identifier. |
| `search` | string | no | Returns items that contain the specified string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "default": true,
      "forms": {
        "count": 1,
        "href": "string"
      },
      "id": "string",
      "name": "Ava Chen",
      "self": {
        "href": "string"
      },
      "shared": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Typeform account ID. |
| `default` | boolean | Whether this is the default workspace. |
| `forms` | object | Workspace forms metadata. |
| `forms.count` | number | Number of forms in workspace. |
| `forms.href` | string | Workspace forms API URL. |
| `id` | string | Workspace ID. |
| `name` | string | Workspace name. |
| `self` | object | Workspace self link object. |
| `self.href` | string | Workspace self URL. |
| `shared` | boolean | Whether the workspace is shared. |

## Native endpoint

Through the native Typeform API, this operation is `GET /accounts/:accountId/workspaces` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-account-workspaces.md) for the provider-specific parameters and requirements.

