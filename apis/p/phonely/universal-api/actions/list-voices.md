# Phonely: List Voices

Retrieves voices from Phonely.

```
POST https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phonely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-voices/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accent": "string",
      "gender": "string",
      "id": "string",
      "isMultiLingualSupport": true,
      "language": "string",
      "name": "Ava Chen",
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
| `accent` | string | Voice accent, when available. |
| `gender` | string | Voice gender label, when available. |
| `id` | string | Voice ID. |
| `isMultiLingualSupport` | boolean | Whether the voice supports multiple languages. |
| `language` | string | Primary voice language. |
| `name` | string | Voice display name. |
| `tags` | array<string> | Voice tags and provider labels. |

## Native endpoint

Through the native Phonely API, this operation is `GET /api/list-voices` (base URL `https://app.phonely.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

