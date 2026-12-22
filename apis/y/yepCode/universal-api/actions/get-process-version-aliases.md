# YepCode: Get process version aliases

Retrieves process version aliases from YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-process-version-aliases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-process-version-aliases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-process-version-aliases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "processId": "string"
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
| `processId` | string | yes | Process ID whose version aliases you want to retrieve. |
| `versionId` | string | no | Optionally filter aliases to a specific process version. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "versionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Timestamp when the alias was created |
| `createdBy` | string | Username of the user who created the alias |
| `id` | string | Alias identifier |
| `name` | string | Alias name |
| `updatedAt` | date | Timestamp when the alias was last updated |
| `updatedBy` | string | Username of the user who last updated the alias |
| `versionId` | string | Version ID currently assigned to the alias |

## Native endpoint

Through the native YepCode API, this operation is `GET /processes/:processId/aliases` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-process-version-aliases.md) for the provider-specific parameters and requirements.

