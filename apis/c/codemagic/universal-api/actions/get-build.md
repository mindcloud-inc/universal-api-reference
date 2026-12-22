# Codemagic: Get Build

Retrieves a specific build from Codemagic.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buildId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buildId": "string"
    }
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
      "app_id": "string",
      "artifacts": [
        {}
      ],
      "branch": "string",
      "build_inputs": {},
      "commit": {},
      "config": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "finished_at": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "index": 1,
      "labels": [
        "string"
      ],
      "release_notes": [
        {}
      ],
      "remote_access_enabled": true,
      "started_at": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "tag": "string",
      "workflow": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `app_id` | string |  |
| `artifacts` | array<object> |  |
| `branch` | string |  |
| `build_inputs` | object |  |
| `commit` | object |  |
| `config` | object |  |
| `created_at` | date |  |
| `finished_at` | date |  |
| `id` | string |  |
| `index` | number |  |
| `labels` | array<string> |  |
| `release_notes` | array<object> |  |
| `remote_access_enabled` | boolean |  |
| `started_at` | date |  |
| `status` | string |  |
| `tag` | string |  |
| `workflow` | object |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/builds/:build_id` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-build.md) for the provider-specific parameters and requirements.

