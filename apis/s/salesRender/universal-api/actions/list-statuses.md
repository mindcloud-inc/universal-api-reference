# SalesRender: List Statuses

Retrieves statuses from SalesRender.

```
POST https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SalesRender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { statusesFetcher { statuses { id name group archived } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesRender/actions/list-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query { statusesFetcher { statuses { id name group archived } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query to execute against SalesRender. Default: `query {\n  statusesFetcher {\n    statuses {\n      id\n      name\n      group\n      archived\n    }\n  }\n}`. Example: `query { statusesFetcher { statuses { id name group archived } } }`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | Optional GraphQL variables object. Default: `{}`. Example: `Optional JSON variables string`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "statusesFetcher": {
          "statuses": [
            {
              "archived": true,
              "group": "string",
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
| `data.statusesFetcher.statuses[].archived` | boolean | Whether the status is archived. |
| `data.statusesFetcher.statuses[].group` | string | Status group enum. |
| `data.statusesFetcher.statuses[].id` | string | Status ID. |
| `data.statusesFetcher.statuses[].name` | string | Status name. |

## Native endpoint

Through the native SalesRender API, this operation is `POST :companyId/CRM` (base URL `https://de.backend.salesrender.com/companies`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-statuses.md) for the provider-specific parameters and requirements.

