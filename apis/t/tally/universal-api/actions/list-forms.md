# Tally: List Forms



```
POST https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tally `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-forms/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-forms/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceIds` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "hasDraftBlocks": true,
      "id": "string",
      "index": 1,
      "isClosed": true,
      "isNameModifiedByUser": true,
      "name": "Ava Chen",
      "numberOfSubmissions": 1,
      "organizationId": "string",
      "status": "string",
      "updatedAt": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `hasDraftBlocks` | boolean |  |
| `id` | string |  |
| `index` | number |  |
| `isClosed` | boolean |  |
| `isNameModifiedByUser` | boolean |  |
| `name` | string |  |
| `numberOfSubmissions` | number |  |
| `organizationId` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Tally API, this operation is `GET forms` (base URL `https://api.tally.so`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-forms.md) for the provider-specific parameters and requirements.

