# ClassDo: List Organization Member Roles

Retrieves organization member roles from ClassDo.

```
POST https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-organization-member-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassDo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-organization-member-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListOrganizationRoles { viewer { roles(input: { first: 50 }) { totalCount edges { node { id } } } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-organization-member-roles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListOrganizationRoles { viewer { roles(input: { first: 50 }) { totalCount edges { node { id } } } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query payload. Default: `query ListOrganizationRoles { viewer { roles(input: { first: 50 }) { totalCount edges { node { id } } } } }`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "viewer": {
          "roles": {
            "edges": [
              {
                "node": {
                  "id": "string"
                }
              }
            ],
            "totalCount": 1
          }
        }
      },
      "errors": [
        {
          "message": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.viewer.roles.edges[].node.id` | string |  |
| `data.viewer.roles.totalCount` | number |  |
| `errors[].message` | string |  |

## Native endpoint

Through the native ClassDo API, this operation is `POST /graphql` (base URL `https://api.classdo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-member-roles.md) for the provider-specific parameters and requirements.

