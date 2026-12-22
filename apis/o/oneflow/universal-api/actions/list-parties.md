# Oneflow: List Parties

Retrieves contract parties from Oneflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-parties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oneflow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-parties/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneflow/actions/list-parties/run', {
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
      "country_code": "string",
      "id": 1,
      "identification_number": "string",
      "my_party": true,
      "name": "Ava Chen",
      "participants": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_code` | string |  |
| `id` | number |  |
| `identification_number` | string |  |
| `my_party` | boolean |  |
| `name` | string |  |
| `participants` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Oneflow API, this operation is `GET /contracts/:contractId/parties` (base URL `https://api.oneflow.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-parties.md) for the provider-specific parameters and requirements.

