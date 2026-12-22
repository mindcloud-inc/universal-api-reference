# ActivityInfo: Get Database Translations

Retrieves ActivityInfo translations by dictionary and language.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-translations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-translations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "dictionaryId": "string",
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-translations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "dictionaryId": "string",
      "language": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | ActivityInfo database ID. |
| `dictionaryId` | string | yes | Dictionary ID, such as database or form/{formId}. |
| `language` | string | yes | ISO two-letter language code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "databaseId": "string",
      "dictionaryId": "string",
      "id": {},
      "language": "string",
      "translatedStrings": [
        {}
      ],
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `databaseId` | string | Database ID. |
| `dictionaryId` | string | Dictionary ID. |
| `id` | object | Dictionary ID object. |
| `language` | string | Language code. |
| `translatedStrings` | array<object> | Translated strings. |
| `version` | number | Dictionary version. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/databases/:databaseId/dictionary/:dictionaryId/:language` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-translations.md) for the provider-specific parameters and requirements.

