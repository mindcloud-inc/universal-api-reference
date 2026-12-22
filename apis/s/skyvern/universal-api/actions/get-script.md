# Skyvern: Get Script

Retrieves a script by ID from Skyvern.

```
POST https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/get-script/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skyvern `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/get-script/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scriptId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/get-script/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scriptId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scriptId` | string | yes | The unique identifier of the script |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "modified_at": "2026-05-07T12:00:00.000Z",
      "organization_id": "string",
      "run_id": "string",
      "script_id": "string",
      "script_revision_id": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Script creation timestamp |
| `deleted_at` | date | Soft delete timestamp |
| `modified_at` | date | Script last modified timestamp |
| `organization_id` | string | Organization ID |
| `run_id` | string | Workflow or task run ID that generated the script |
| `script_id` | string | Stable script identifier |
| `script_revision_id` | string | Unique identifier for this script revision |
| `version` | number | Script version number |

## Native endpoint

Through the native Skyvern API, this operation is `GET /v1/scripts/:script_id` (base URL `https://api.skyvern.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-script.md) for the provider-specific parameters and requirements.

