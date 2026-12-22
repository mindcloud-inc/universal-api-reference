# Grist: List Workspaces

Finds workspaces in a Grist organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "current"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/list-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "current"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | list<number> | yes | Organization ID or current Default: `current`. |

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
          "public": true,
          "trunkId": {},
          "type": {},
          "updatedAt": "string",
          "urlId": "https://example.com"
        }
      ],
      "id": 1,
      "isSupportWorkspace": true,
      "name": "Ava Chen",
      "orgDomain": "string",
      "owner": {
        "anonymous": true,
        "createdAt": "string",
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen",
        "options": {
          "locale": "string"
        },
        "picture": {},
        "ref": "string",
        "type": "string"
      },
      "public": true,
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
| `docs[].public` | boolean |  |
| `docs[].trunkId` | object |  |
| `docs[].type` | object |  |
| `docs[].updatedAt` | string |  |
| `docs[].urlId` | string |  |
| `id` | number |  |
| `isSupportWorkspace` | boolean |  |
| `name` | string |  |
| `orgDomain` | string |  |
| `owner.anonymous` | boolean |  |
| `owner.createdAt` | string |  |
| `owner.email` | string |  |
| `owner.id` | number |  |
| `owner.name` | string |  |
| `owner.options.locale` | string |  |
| `owner.picture` | object |  |
| `owner.ref` | string |  |
| `owner.type` | string |  |
| `public` | boolean |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Grist API, this operation is `GET /orgs/:orgId/workspaces` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

