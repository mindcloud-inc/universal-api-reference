# Uberduck: List Voices

Retrieves available voice options from Uberduck.

```
POST https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uberduck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uberduck/actions/list-voices/run', {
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
| `age` | string | no | Filter voices by age. |
| `gender` | string | no | Filter voices by gender. |
| `accent` | string | no | Filter voices by accent. |
| `mood` | string | no | Filter voices by mood. |
| `style` | string | no | Filter voices by style. |
| `language` | string | no | Filter voices by language. |
| `limit` | number | no | Maximum number of voices to return. |
| `offset` | number | no | Number of voices to skip. |
| `private` | boolean | no | Whether to include private voices. |
| `name` | string | no | Filter voices by name. |
| `uuid` | string | no | Filter voices by voice UUID. |
| `model` | string | no | Filter voices by model ID. |
| `tag` | string | no | Filter voices by tag. |
| `searchTerm` | string | no | Keyword search across voice name and display name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "total": 1,
      "voices": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total` | number | Total number of voices matching the filter. |
| `voices` | array<object> | List of matching voices. |

## Native endpoint

Through the native Uberduck API, this operation is `GET /v1/voices` (base URL `https://api.uberduck.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

