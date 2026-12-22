# Hume: List voices



```
POST https://connect.mindcloud.co/v2/universal/apps/hume/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "provider": "HUME_AI"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hume/actions/list-voices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "provider": "HUME_AI"
    },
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
| `provider` | list | yes | Voice provider to list. HUME_AI returns shared Voice Library voices; CUSTOM_VOICE returns custom voices in the account. One of: `0`, `1`. Default: `HUME_AI`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ascendingOrder` | boolean | no | When true, returns voices in ascending order. |
| `filterTag` | string | no | Filter voices by tag using TAG:TAG_VALUE syntax, for example GENDER:Male. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": 1,
      "description": "string",
      "id": "string",
      "modifiedOn": 1,
      "name": "Ava Chen",
      "provider": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | number |  |
| `description` | string |  |
| `id` | string |  |
| `modifiedOn` | number |  |
| `name` | string |  |
| `provider` | string |  |

## Native endpoint

Through the native Hume API, this operation is `GET /v0/tts/voices` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

