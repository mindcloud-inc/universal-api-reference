# Autom: Search Google Videos

Finds Google video results in Autom.

```
POST https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-videos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-google-videos/run', {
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
| `query` | string | yes | The video search query to run. Example: `MindCloud`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gl` | string | no | Two-letter Google country code such as us, uk, or fr. Example: `us`. |
| `hl` | string | no | Two-letter Google language code such as en, es, or fr. Example: `en`. |
| `page` | number | no | Result page number to request. Example: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Autom API returns.

## Native endpoint

Through the native Autom API, this operation is `GET /v1/google/videos` (base URL `https://api.autom.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-videos.md) for the provider-specific parameters and requirements.

