# Dappier: Search Real Time Data

Retrieves a real-time AI search response from Dappier.

```
POST https://connect.mindcloud.co/v2/universal/apps/dappier/actions/search-real-time-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dappier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dappier/actions/search-real-time-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aiModelId": "am_01j06ytn18ejftedz6dyhz2b15",
    "query": "What is the weather in Austin today?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dappier/actions/search-real-time-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aiModelId": "am_01j06ytn18ejftedz6dyhz2b15",
      "query": "What is the weather in Austin today?"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aiModelId` | string | yes | The ID of the AI model to query. Default: `am_01j06ytn18ejftedz6dyhz2b15`. |
| `query` | string | yes | The query text to be passed to the AI model. Default: `What is the weather in Austin today?`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dappier API returns.

## Native endpoint

Through the native Dappier API, this operation is `POST /app/aimodel/:aiModelId` (base URL `https://api.dappier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-real-time-data.md) for the provider-specific parameters and requirements.

