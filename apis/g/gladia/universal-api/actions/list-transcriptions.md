# Gladia: List Transcriptions

Retrieves transcription jobs from the Gladia API.

```
POST https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-transcriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gladia `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-transcriptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-transcriptions/run', {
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
| `date` | date | no | Filter items relevant to a specific date in ISO format. |
| `beforeDate` | date | no | Include items that occurred before the specified date. |
| `afterDate` | date | no | Include items that occurred after the specified date. |
| `status` | list<string> | no | Filter the list based on Gladia job status. One of: `0`, `1`, `2`, `3`. Accepts multiple values as an array. |
| `kind` | list<string> | no | Filter the list based on Gladia job kind. One of: `0`, `1`. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "current": "string",
      "first": "string",
      "items": [
        {}
      ],
      "next": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current` | string |  |
| `first` | string |  |
| `items` | array<object> |  |
| `next` | string |  |

## Native endpoint

Through the native Gladia API, this operation is `GET /v2/transcription` (base URL `https://api.gladia.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-transcriptions.md) for the provider-specific parameters and requirements.

