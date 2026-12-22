# WebSpellChecker: Get Status

Retrieves application engine status from WebSpellChecker.

```
POST https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/get-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebSpellChecker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/get-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webSpellChecker/actions/get-status/run', {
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
      "EnglishAutocomplete": {
        "active": true,
        "reason": "string"
      },
      "GrammarCheckEngine": {
        "active": true
      },
      "SpellCheckEngine": {
        "active": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `EnglishAutocomplete` | object | English autocomplete engine status. |
| `EnglishAutocomplete.active` | boolean | Whether autocomplete is active. |
| `EnglishAutocomplete.reason` | string | Reason returned when autocomplete is inactive. |
| `GrammarCheckEngine` | object | Grammar-check engine status. |
| `GrammarCheckEngine.active` | boolean | Whether grammar-check is active. |
| `SpellCheckEngine` | object | Spell-check engine status. |
| `SpellCheckEngine.active` | boolean | Whether spell-check is active. |

## Native endpoint

Through the native WebSpellChecker API, this operation is `GET /` (base URL `https://svc.webspellchecker.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-status.md) for the provider-specific parameters and requirements.

