# Urban Dictionary: Look Up Definitions



```
POST https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Urban Dictionary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "e.g., yeet"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urbanDictionary/actions/look-up-definitions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "e.g., yeet"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `term` | string | yes | Word or phrase to look up. Example: `e.g., yeet`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": "string",
      "current_vote": "string",
      "defid": 1,
      "definition": "string",
      "example": "string",
      "permalink": "https://example.com",
      "sound_urls": [
        "https://example.com"
      ],
      "thumbs_down": 1,
      "thumbs_up": 1,
      "word": "string",
      "written_on": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | string | Definition author. |
| `current_vote` | string | Current vote state. |
| `defid` | number | Definition identifier. |
| `definition` | string | Community-submitted definition text. |
| `example` | string | Community-submitted usage example. |
| `permalink` | string | URL for the definition. |
| `sound_urls` | array<string> | Associated sound URLs when available. |
| `thumbs_down` | number | Negative vote count. |
| `thumbs_up` | number | Positive vote count. |
| `word` | string | Defined word or phrase. |
| `written_on` | date | Definition submission timestamp. |

## Native endpoint

Through the native Urban Dictionary API, this operation is `GET /v0/define` (base URL `https://api.urbandictionary.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/look-up-definitions.md) for the provider-specific parameters and requirements.

