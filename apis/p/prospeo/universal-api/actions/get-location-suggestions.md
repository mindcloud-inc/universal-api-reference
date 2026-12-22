# Prospeo: Get Location Suggestions

Finds location suggestions in Prospeo.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-location-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-location-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationSearch": "united states"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-location-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationSearch": "united states"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationSearch` | string | yes | Search query to find location suggestions. Minimum 2 characters. Default: `united states`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "jobTitleSuggestions": [
        "string"
      ],
      "locationSuggestions": [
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
| `error` | boolean |  |
| `jobTitleSuggestions` | array<string> |  |
| `locationSuggestions` | array<object> |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /search-suggestions` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-suggestions.md) for the provider-specific parameters and requirements.

