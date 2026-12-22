# e-Boekhouden.nl: List Mutations

Retrieves mutations from e-Boekhouden.nl.

```
POST https://connect.mindcloud.co/v2/universal/apps/e-boekhouden-nl/actions/list-mutations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a e-Boekhouden.nl `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e-boekhouden-nl/actions/list-mutations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/e-boekhouden-nl/actions/list-mutations/run', {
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
| `type` | number | no | Only retrieves mutations of this type. |
| `id` | number | no | Only retrieves mutations with this number. |
| `description` | string | no | Only retrieves mutations with this description. |
| `invoiceNumber` | string | no | Only retrieves mutations with this invoice number. |
| `date` | date | no | Only retrieves mutations with this date. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | The number of items to retrieve. |
| `offset` | number | no | The number of items to skip. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native e-Boekhouden.nl API returns.

## Native endpoint

Through the native e-Boekhouden.nl API, this operation is `GET /v1/mutation` (base URL `https://api.e-boekhouden.nl`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-mutations.md) for the provider-specific parameters and requirements.

