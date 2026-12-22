# SalesRender: List Warehouses

Retrieves warehouses from SalesRender.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-warehouses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesRender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-warehouses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query {\n  warehousesFetcher {\n    warehouses {\n      id\n      name\n      archived\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-warehouses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query {\n  warehousesFetcher {\n    warehouses {\n      id\n      name\n      archived\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query to execute. Default: `query {\n  warehousesFetcher {\n    warehouses {\n      id\n      name\n      archived\n    }\n  }\n}`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | GraphQL variables object. Default: `{}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "warehousesFetcher": {
          "warehouses": [
            {
              "archived": true,
              "id": "string",
              "name": "Ava Chen"
            }
          ]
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
| `data.warehousesFetcher.warehouses[].archived` | boolean |  |
| `data.warehousesFetcher.warehouses[].id` | string |  |
| `data.warehousesFetcher.warehouses[].name` | string |  |

## Native endpoint

Through the native SalesRender API, this operation is `POST :companyId/CRM` (base URL `https://de.backend.salesrender.com/companies`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-warehouses.md) for the provider-specific parameters and requirements.

