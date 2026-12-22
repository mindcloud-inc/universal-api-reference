# Stripo: Download Template Translations JSON

Downloads template translations as a JSON file from Stripo.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripo/actions/download-template-translations-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/download-template-translations-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "targetLanguages[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripo/actions/download-template-translations-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "targetLanguages[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The template ID. |
| `targetLanguages[]` | array<string> | yes | Target language codes in locale format. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "targetLanguages": [
        "string"
      ],
      "translations": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `targetLanguages` | array<string> | Target language codes included in the translation JSON request. |
| `translations` | object | Translation JSON payload returned by Stripo. |

## Native endpoint

Through the native Stripo API, this operation is `POST /templates/:id/translation-versions/json` (base URL `https://my.stripo.email/emailgeneration/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-template-translations-json.md) for the provider-specific parameters and requirements.

