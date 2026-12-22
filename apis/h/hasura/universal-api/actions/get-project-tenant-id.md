# Hasura: Get Project Tenant ID

Retrieves a Hasura project tenant ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasura/actions/get-project-tenant-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hasura `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasura/actions/get-project-tenant-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasura/actions/get-project-tenant-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Hasura Cloud project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "projects_by_pk": {
          "id": "string",
          "tenant": {
            "id": "string"
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.projects_by_pk.id` | string | Project ID. |
| `data.projects_by_pk.tenant.id` | string | Tenant ID associated with the project. |

## Native endpoint

Through the native Hasura API, this operation is `POST /v1/graphql` (base URL `https://data.pro.hasura.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-tenant-id.md) for the provider-specific parameters and requirements.

