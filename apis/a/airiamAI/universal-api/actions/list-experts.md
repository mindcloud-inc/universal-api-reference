# Airiam AI: List Experts

Retrieves a list of experts from Airiam AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-experts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airiam AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-experts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airiamAI/actions/list-experts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `showPublic` | boolean | no | Whether to include public experts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "isPublic": true,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Description of the Plus entry. |
| `id` | string | Unique identifier for the Plus entry. |
| `isPublic` | boolean | Whether the entry is public. |
| `title` | string | Title of the Plus entry. |

## Native endpoint

Through the native Airiam AI API, this operation is `GET /api/v1/plus` (base URL `https://platform.sectorflow.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-experts.md) for the provider-specific parameters and requirements.

