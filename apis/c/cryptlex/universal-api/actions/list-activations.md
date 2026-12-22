# Cryptlex: List Activations

Retrieves activations from Cryptlex.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/list-activations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptlex `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/list-activations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/list-activations/run', {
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
| `page` | number | no | Page number. |
| `limit` | number | no | Number of records per page (1-100). |
| `sort` | string | no | Sort expression such as -createdAt. |
| `search` | string | no | Search string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appVersion": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "hostname": "Ava Chen",
      "id": "string",
      "lastSyncedAt": "2026-05-07T12:00:00.000Z",
      "licenseId": "string",
      "offline": true,
      "os": "string",
      "productId": "string",
      "releaseVersion": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appVersion` | string |  |
| `createdAt` | date |  |
| `expiresAt` | date |  |
| `hostname` | string |  |
| `id` | string |  |
| `lastSyncedAt` | date |  |
| `licenseId` | string |  |
| `offline` | boolean |  |
| `os` | string |  |
| `productId` | string |  |
| `releaseVersion` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Cryptlex API, this operation is `GET /v3/activations` (base URL `https://api.cryptlex.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-activations.md) for the provider-specific parameters and requirements.

