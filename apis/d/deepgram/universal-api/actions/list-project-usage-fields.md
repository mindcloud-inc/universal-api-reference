# Deepgram: List Project Usage Fields

Retrieves project usage fields from Deepgram.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-usage-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepgram `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-usage-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-usage-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `projectId` | string | yes | Deepgram project identifier. |
| `start` | string | no | Start date for the requested usage-field range in YYYY-MM-DD format. |
| `end` | string | no | End date for the requested usage-field range in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessors": [
        "string"
      ],
      "features": [
        "string"
      ],
      "models": [
        {}
      ],
      "processingMethods": [
        "string"
      ],
      "tags": [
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
| `accessors` | array<string> |  |
| `features` | array<string> |  |
| `models` | array<object> |  |
| `processingMethods` | array<string> |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native Deepgram API, this operation is `GET /v1/projects/:project_id/usage/fields` (base URL `https://api.deepgram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-usage-fields.md) for the provider-specific parameters and requirements.

