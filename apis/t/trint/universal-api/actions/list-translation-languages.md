# Trint: List Translation Languages

Retrieves translation languages from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-translation-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-translation-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-translation-languages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "translationLanguages": [
          {
            "languageCode": "string",
            "languageName": "Ava Chen"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.translationLanguages` | array<object> | Supported translation languages. |
| `data.translationLanguages[].languageCode` | string | Language code accepted by the translation API. |
| `data.translationLanguages[].languageName` | string | Display name of the translation language. |

## Native endpoint

Through the native Trint API, this operation is `GET https://translation.api.trint.com/translation-languages` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-translation-languages.md) for the provider-specific parameters and requirements.

