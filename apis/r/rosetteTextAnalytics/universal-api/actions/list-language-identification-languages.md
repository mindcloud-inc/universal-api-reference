# Rosette Text Analytics: List Language Identification Languages



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-language-identification-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-language-identification-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-language-identification-languages/run', {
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
      "supportedLanguages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `supportedLanguages` | array<object> |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `GET /language/supported-languages` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-language-identification-languages.md) for the provider-specific parameters and requirements.

