# Fun Translations: Translate to Shakespeare



```
POST https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-shakespeare/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fun Translations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-shakespeare/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-shakespeare/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `text` | string | yes | Required text to translate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contents": {},
      "success": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contents` | object |  |
| `success` | object |  |

## Native endpoint

Through the native Fun Translations API, this operation is `POST /shakespeare` (base URL `https://api.funtranslations.com/translate`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/translate-shakespeare.md) for the provider-specific parameters and requirements.

