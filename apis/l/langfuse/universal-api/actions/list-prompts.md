# Langfuse: List Prompts

Retrieves prompts from Langfuse.

```
POST https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-prompts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langfuse `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-prompts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langfuse/actions/list-prompts/run', {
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
| `fromUpdatedAt` | string | no |  |
| `label` | string | no |  |
| `name` | string | no |  |
| `tag` | string | no |  |
| `toUpdatedAt` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "labels": [
        "string"
      ],
      "lastConfig": "string",
      "lastUpdatedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "tags": [
        "string"
      ],
      "type": "string",
      "versions": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `labels` | array<string> |  |
| `lastConfig` | string |  |
| `lastUpdatedAt` | date |  |
| `name` | string |  |
| `tags` | array<string> |  |
| `type` | string |  |
| `versions` | array<number> |  |

## Native endpoint

Through the native Langfuse API, this operation is `GET /v2/prompts` (base URL `https://cloud.langfuse.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-prompts.md) for the provider-specific parameters and requirements.

