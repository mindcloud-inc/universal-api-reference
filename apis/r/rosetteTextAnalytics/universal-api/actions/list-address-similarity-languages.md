# Rosette Text Analytics: List Address Similarity Languages



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-address-similarity-languages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-address-similarity-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/list-address-similarity-languages/run', {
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
      "supportedLanguagePairs": [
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
| `supportedLanguagePairs` | array<object> |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `GET /address-similarity/supported-languages` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-address-similarity-languages.md) for the provider-specific parameters and requirements.

