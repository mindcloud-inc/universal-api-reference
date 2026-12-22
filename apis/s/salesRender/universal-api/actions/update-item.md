# SalesRender: Update Item

Updates an existing item in SalesRender.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/update-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesRender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/update-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "mutation UpdateItem($input: UpdateItemInput!) {\n  itemMutation {\n    updateItem(input: $input) {\n      id\n      name\n      units\n      archived\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/update-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "mutation UpdateItem($input: UpdateItemInput!) {\n  itemMutation {\n    updateItem(input: $input) {\n      id\n      name\n      units\n      archived\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | GraphQL variables object. Set `input` to a valid UpdateItemInput payload. Default: `{"input":{}}`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL mutation to execute. Default: `mutation UpdateItem($input: UpdateItemInput!) {\n  itemMutation {\n    updateItem(input: $input) {\n      id\n      name\n      units\n      archived\n    }\n  }\n}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "itemMutation": {
          "updateItem": {
            "archived": true,
            "id": "string",
            "name": "Ava Chen",
            "units": "string"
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
| `data.itemMutation.updateItem.archived` | boolean |  |
| `data.itemMutation.updateItem.id` | string |  |
| `data.itemMutation.updateItem.name` | string |  |
| `data.itemMutation.updateItem.units` | string |  |

## Native endpoint

Through the native SalesRender API, this operation is `POST :companyId/CRM` (base URL `https://de.backend.salesrender.com/companies`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-item.md) for the provider-specific parameters and requirements.

