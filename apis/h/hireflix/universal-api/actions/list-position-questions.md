# Hireflix: List Position Questions

Retrieves interview questions for a position in Hireflix.

```
POST https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hireflix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-position-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.id` | string | yes | The Hireflix position ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "media": {
        "createdAt": 1,
        "id": "string",
        "thumbnail": "string",
        "type": "string",
        "url": "https://example.com"
      },
      "notes": "string",
      "retakes": 1,
      "timeToAnswer": 1,
      "timeToThink": 1,
      "title": "string",
      "transcriptionLanguage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `media.createdAt` | number |  |
| `media.id` | string |  |
| `media.thumbnail` | string |  |
| `media.type` | string |  |
| `media.url` | string |  |
| `notes` | string |  |
| `retakes` | number |  |
| `timeToAnswer` | number |  |
| `timeToThink` | number |  |
| `title` | string |  |
| `transcriptionLanguage` | string |  |

## Native endpoint

Through the native Hireflix API, this operation is `POST me` (base URL `https://api.hireflix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-position-questions.md) for the provider-specific parameters and requirements.

