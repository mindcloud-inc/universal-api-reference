# Grok: Tokenize Text

Creates a tokenized representation of text in Grok.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/tokenize-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/tokenize-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "string",
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/tokenize-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "string",
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | string | yes | Model ID to tokenize with. |
| `text` | string | yes | Text content to tokenize. |
| `user` | string | no | Optional user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tokenIds": [
        {
          "stringToken": "string",
          "tokenBytes": [
            1
          ],
          "tokenId": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tokenIds` | array<object> | Tokenized representation of the input text. |
| `tokenIds[].stringToken` | string | String form of the token. |
| `tokenIds[].tokenBytes` | array<number> | Raw byte values for the token. |
| `tokenIds[].tokenId` | number | Numeric token identifier. |

## Native endpoint

Through the native Grok API, this operation is `POST /v1/tokenize-text` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/tokenize-text.md) for the provider-specific parameters and requirements.

