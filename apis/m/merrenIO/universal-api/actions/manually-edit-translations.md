# MerrenIO: Manually Edit Translations



```
POST https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/manually-edit-translations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MerrenIO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/manually-edit-translations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "680000000000000000000000",
    "questionId": "690000000000000000000000",
    "languageType": "Spanish",
    "translatedText": "Texto traducido"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/manually-edit-translations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "680000000000000000000000",
      "questionId": "690000000000000000000000",
      "languageType": "Spanish",
      "translatedText": "Texto traducido"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | Survey containing the translation to edit. Example: `680000000000000000000000`. |
| `questionId` | string | yes | Question whose translation should be updated. Example: `690000000000000000000000`. |
| `languageType` | string | yes | Language to edit. Default: `Spanish`. |
| `translatedText` | string | yes | Replacement translation text. Example: `Texto traducido`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MerrenIO API returns.

## Native endpoint

Through the native MerrenIO API, this operation is `POST /question/updateTranslationQustion` (base URL `https://app.merren.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/manually-edit-translations.md) for the provider-specific parameters and requirements.

