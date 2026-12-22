# Autom: Search Google Autocomplete Suggestions

Finds Google autocomplete suggestions in Autom.

```
POST https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-autocomplete-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-autocomplete-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "MindCloud"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-autocomplete-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "MindCloud"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The query to get autocomplete suggestions for. Example: `MindCloud`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "searchParameters": {
        "cp": 1,
        "engine": "string",
        "gl": "string",
        "googleDomain": "string",
        "hl": "string",
        "q": "string"
      },
      "suggestions": [
        {
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `searchParameters.cp` | number |  |
| `searchParameters.engine` | string |  |
| `searchParameters.gl` | string |  |
| `searchParameters.googleDomain` | string |  |
| `searchParameters.hl` | string |  |
| `searchParameters.q` | string |  |
| `suggestions[].value` | string |  |

## Native endpoint

Through the native Autom API, this operation is `GET /v1/google/search/autocomplete` (base URL `https://api.autom.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-autocomplete-suggestions.md) for the provider-specific parameters and requirements.

