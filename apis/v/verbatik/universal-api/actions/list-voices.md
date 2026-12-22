# Verbatik: List Voices

Retrieves a list of voices from Verbatik.

```
POST https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verbatik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verbatik/actions/list-voices/run', {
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
      "gender": "string",
      "id": "string",
      "is_neural": true,
      "language_code": "string",
      "language_name": "Ava Chen",
      "name": "Ava Chen",
      "sample_url": "https://example.com",
      "styles": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gender` | string |  |
| `id` | string |  |
| `is_neural` | boolean |  |
| `language_code` | string |  |
| `language_name` | string |  |
| `name` | string |  |
| `sample_url` | string |  |
| `styles[]` | array<string> |  |

## Native endpoint

Through the native Verbatik API, this operation is `GET /v1/voices` (base URL `https://api.verbatik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

