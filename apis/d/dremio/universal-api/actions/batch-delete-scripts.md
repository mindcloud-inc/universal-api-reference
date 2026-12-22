# Dremio: Batch Delete Scripts

Deletes scripts from a Dremio project in batch.

```
POST https://connect.mindcloud.co/v2/universal/apps/dremio/actions/batch-delete-scripts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dremio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dremio/actions/batch-delete-scripts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dremio/actions/batch-delete-scripts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | list<string> | yes |  |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "notFoundIds": [
        "string"
      ],
      "otherErrorIds": [
        "string"
      ],
      "unauthorizedIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `notFoundIds` | array<string> |  |
| `otherErrorIds` | array<string> |  |
| `unauthorizedIds` | array<string> |  |

## Native endpoint

Through the native Dremio API, this operation is `POST /projects/:project_id/scripts:batchDelete` (base URL `https://api.dremio.cloud/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/batch-delete-scripts.md) for the provider-specific parameters and requirements.

