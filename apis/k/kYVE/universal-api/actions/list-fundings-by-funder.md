# KYVE: List Fundings By Funder



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/list-fundings-by-funder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/list-fundings-by-funder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/list-fundings-by-funder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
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
| `address` | string | yes | KYVE funder address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fundings": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fundings` | array<object> |  |
| `pagination` | object |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/query/v1beta1/fundings_by_funder/{address}` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-fundings-by-funder.md) for the provider-specific parameters and requirements.

