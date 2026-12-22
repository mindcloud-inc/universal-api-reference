# Productive.io: List Project Assignments

Retrieves project assignments from your Productive.io account.

```
POST https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-project-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productive.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-project-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/list-project-assignments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `personId` | string | no | Filter project assignments by person ID. |
| `projectId` | string | no | Filter project assignments by project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "budgetsFilterId": 1,
        "createdAt": "string",
        "dealsFilterId": 1,
        "defaultFilterId": 1,
        "docsFilterId": 1,
        "invoicesFilterId": 1,
        "preferences": "string",
        "tasksLayoutId": 1,
        "watched": true
      },
      "id": "string",
      "relationships": {
        "budgetsFavoriteFilter": {
          "meta": {
            "included": true
          }
        },
        "dealsFavoriteFilter": {
          "meta": {
            "included": true
          }
        },
        "docsFavoriteFilter": {
          "meta": {
            "included": true
          }
        },
        "favoriteFilter": {
          "meta": {
            "included": true
          }
        },
        "invoicesFavoriteFilter": {
          "meta": {
            "included": true
          }
        },
        "organization": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "person": {
          "meta": {
            "included": true
          }
        },
        "project": {
          "meta": {
            "included": true
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.budgetsFilterId` | number |  |
| `attributes.createdAt` | string |  |
| `attributes.dealsFilterId` | number |  |
| `attributes.defaultFilterId` | number |  |
| `attributes.docsFilterId` | number |  |
| `attributes.invoicesFilterId` | number |  |
| `attributes.preferences` | string |  |
| `attributes.tasksLayoutId` | number |  |
| `attributes.watched` | boolean |  |
| `id` | string |  |
| `relationships.budgetsFavoriteFilter.meta.included` | boolean |  |
| `relationships.dealsFavoriteFilter.meta.included` | boolean |  |
| `relationships.docsFavoriteFilter.meta.included` | boolean |  |
| `relationships.favoriteFilter.meta.included` | boolean |  |
| `relationships.invoicesFavoriteFilter.meta.included` | boolean |  |
| `relationships.organization.data.id` | string |  |
| `relationships.organization.data.type` | string |  |
| `relationships.person.meta.included` | boolean |  |
| `relationships.project.meta.included` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Productive.io API, this operation is `GET /project_assignments` (base URL `https://api.productive.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-assignments.md) for the provider-specific parameters and requirements.

