# Grist: Get Workspace

Retrieves a workspace from Grist.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | list<number> | yes | Workspace ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access": "string",
      "createdAt": "string",
      "docs": [
        {
          "access": "string",
          "createdAt": "string",
          "id": "string",
          "isPinned": true,
          "name": "Ava Chen",
          "trunkId": {},
          "type": {},
          "updatedAt": "string",
          "urlId": "https://example.com"
        }
      ],
      "id": 1,
      "isSupportWorkspace": true,
      "name": "Ava Chen",
      "org": {
        "createdAt": "string",
        "domain": "string",
        "host": {},
        "id": 1,
        "name": "Ava Chen",
        "owner": {
          "createdAt": "string",
          "id": 1,
          "name": "Ava Chen",
          "picture": {},
          "ref": "string",
          "type": "string"
        },
        "updatedAt": "string"
      },
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access` | string |  |
| `createdAt` | string |  |
| `docs[].access` | string |  |
| `docs[].createdAt` | string |  |
| `docs[].id` | string |  |
| `docs[].isPinned` | boolean |  |
| `docs[].name` | string |  |
| `docs[].trunkId` | object |  |
| `docs[].type` | object |  |
| `docs[].updatedAt` | string |  |
| `docs[].urlId` | string |  |
| `id` | number |  |
| `isSupportWorkspace` | boolean |  |
| `name` | string |  |
| `org.createdAt` | string |  |
| `org.domain` | string |  |
| `org.host` | object |  |
| `org.id` | number |  |
| `org.name` | string |  |
| `org.owner.createdAt` | string |  |
| `org.owner.id` | number |  |
| `org.owner.name` | string |  |
| `org.owner.picture` | object |  |
| `org.owner.ref` | string |  |
| `org.owner.type` | string |  |
| `org.updatedAt` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Grist API, this operation is `GET /workspaces/:workspaceId` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

