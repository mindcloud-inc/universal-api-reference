# Rosette Text Analytics: Translate Name



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/translate-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/translate-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "targetLanguage": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/translate-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "targetLanguage": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Name to transliterate. |
| `targetLanguage` | string | yes | Three-letter ISO 639-3 target language code. |
| `sourceScript` | string | no | Script of the input name as a four-letter ISO 15924 code. |
| `sourceLanguageOfUse` | string | no | Language of the name as used in the input, as a three-letter ISO 639-3 code. |
| `sourceLanguageOfOrigin` | string | no | Native language the name originates in, as a three-letter ISO 639-3 code. |
| `targetScript` | string | no | Four-letter ISO 15924 target script code. |
| `entityType` | string | no | PERSON (default), LOCATION, or ORGANIZATION. Default: `PERSON`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `targetScheme` | string | no | Advanced transliteration scheme abbreviation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidence": 1,
      "extendedInformation": {},
      "sourceLanguageOfUse": "string",
      "sourceScript": "string",
      "targetLanguage": "string",
      "targetScheme": "string",
      "targetScript": "string",
      "translation": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | number |  |
| `extendedInformation` | object |  |
| `sourceLanguageOfUse` | string |  |
| `sourceScript` | string |  |
| `targetLanguage` | string |  |
| `targetScheme` | string |  |
| `targetScript` | string |  |
| `translation` | string |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `POST /name-translation` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/translate-name.md) for the provider-specific parameters and requirements.

