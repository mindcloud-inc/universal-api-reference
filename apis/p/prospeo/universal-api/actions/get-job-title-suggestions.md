# Prospeo: Get Job Title Suggestions

Finds job title suggestions in Prospeo.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-job-title-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-job-title-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobTitleSearch": "software engineer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/get-job-title-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobTitleSearch": "software engineer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobTitleSearch` | string | yes | Search query to find job title suggestions. Minimum 2 characters. Default: `software engineer`. |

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

Through the native Prospeo API, this operation is `POST /search-suggestions` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-title-suggestions.md) for the provider-specific parameters and requirements.

