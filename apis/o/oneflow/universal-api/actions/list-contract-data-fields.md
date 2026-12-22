# Oneflow: List Contract Data Fields

Retrieves contract data fields from Oneflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-contract-data-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oneflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-contract-data-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contractId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-contract-data-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contractId": "string"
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
| `contractId` | string | yes | The Oneflow contract ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "custom_id": "string",
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "placeholder": "string",
      "source": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `custom_id` | string |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `placeholder` | string |  |
| `source` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Oneflow API, this operation is `GET /contracts/:contractId/data_fields` (base URL `https://api.oneflow.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contract-data-fields.md) for the provider-specific parameters and requirements.

