# Quilia: List Cases



```
POST https://connect.mindcloud.co/v2/universal/apps/quilia/actions/list-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quilia `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quilia/actions/list-cases/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quilia/actions/list-cases/run', {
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
| `filter.client_id` | string | no | Filter by client_id. See endpoint description for syntax. |
| `filter.client_name` | string | no | Filter by client_name. See endpoint description for syntax. |
| `filter.status` | string | no | Filter by status. See endpoint description for syntax. |
| `filter.type` | string | no | Filter by type. See endpoint description for syntax. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Quilia API returns.

## Native endpoint

Through the native Quilia API, this operation is `GET cases` (base URL `https://api.quilia.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-cases.md) for the provider-specific parameters and requirements.

