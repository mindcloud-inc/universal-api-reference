# Codemagic: Get Build Actions

Retrieves actions for a specific Codemagic build.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buildId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-actions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buildId": "string"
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
| `buildId` | string | yes | Codemagic build identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "finished_at": "2026-05-07T12:00:00.000Z",
      "has_test_results": true,
      "id": "string",
      "name": "Ava Chen",
      "script": "string",
      "started_at": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `finished_at` | date |  |
| `has_test_results` | boolean |  |
| `id` | string |  |
| `name` | string |  |
| `script` | string |  |
| `started_at` | date |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/builds/:build_id/actions` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-build-actions.md) for the provider-specific parameters and requirements.

