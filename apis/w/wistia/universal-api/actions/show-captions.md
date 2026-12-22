# Wistia: Show Captions

Retrieves captions for a Wistia media in one language.

```
POST https://connect.mindcloud.co/v2/universal/apps/wistia/actions/show-captions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wistia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wistia/actions/show-captions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaHashedId": "string",
    "languageCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wistia/actions/show-captions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaHashedId": "string",
      "languageCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaHashedId` | string | yes |  |
| `languageCode` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "englishName": "Ava Chen",
      "id": "string",
      "isDraft": true,
      "language": "string",
      "nativeName": "Ava Chen",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string | A cursor for stable pagination based on current `sort_by` order. You can pass this to `cursor[before]` or `cursor[after]` as a parameter to fetch the records before or after this record in the same sort order. This is only populated if records were fetched with `cursor[enabled]`, or `cursor[before]` or `cursor[after]`. |
| `englishName` | string | English name of the language. |
| `id` | string | The unique hashed identifier of the time-coded transcript. |
| `isDraft` | boolean |  |
| `language` | string | A 3 character language code as specified by ISO-639–2. |
| `nativeName` | string | Native name of the language. |
| `text` | string | The text of the captions for the specified language in SRT format. |

## Native endpoint

Through the native Wistia API, this operation is `GET /modern/medias/:mediaHashedId/captions/:languageCode` (base URL `https://api.wistia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-captions.md) for the provider-specific parameters and requirements.

