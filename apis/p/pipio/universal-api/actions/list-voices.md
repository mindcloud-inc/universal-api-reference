# Pipio: List Voices

Finds available voice options in Pipio.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-voices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-voices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipio/actions/list-voices/run', {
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
| `languages` | string | no | Filter voices by language code. Default: `en-US`. Example: `en-US`. |
| `gender` | list | no | Filter voices by gender. One of: `female`, `male`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `voiceTypes` | list | no | Filter voices by voice type. One of: `Character`, `Conversational`, `Narration`, `Promotional`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "more": true,
      "page": 1,
      "pageSize": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Voice records for the current page. |
| `more` | boolean | Whether another page exists. |
| `page` | number | Current page number. |
| `pageSize` | number | Items requested per page. |
| `total` | number | Total matching voices. |

## Native endpoint

Through the native Pipio API, this operation is `GET /voice` (base URL `https://avatar.pipio.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-voices.md) for the provider-specific parameters and requirements.

