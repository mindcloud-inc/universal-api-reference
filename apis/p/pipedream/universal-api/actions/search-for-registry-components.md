# Pipedream: Search for registry components

Finds registry components in Pipedream by natural-language query.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/search-for-registry-components/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/search-for-registry-components/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/search-for-registry-components/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appSlug` | string | no | Optional app name slug to filter results for a single app. |
| `debug` | boolean | no | Return additional debug data for result inspection when true. |
| `query` | string | yes | The natural-language query used to search the global registry. |
| `similarityThreshold` | number | no | Optional minimum similarity score between 0 and 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": [
        "string"
      ],
      "sources": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array<string> |  |
| `sources` | array<string> |  |

## Native endpoint

Through the native Pipedream API, this operation is `GET /components/search` (base URL `https://api.pipedream.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-for-registry-components.md) for the provider-specific parameters and requirements.

