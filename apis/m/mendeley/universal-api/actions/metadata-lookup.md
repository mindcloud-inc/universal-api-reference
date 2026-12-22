# Mendeley: Metadata Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/metadata-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendeley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/metadata-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/metadata-lookup/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `doi` | string | no | Digital Object Identifier to match. Example: `10.1038/35095137`. |
| `title` | string | no | Title terms to match. Example: `How To Choose a Good Scientific Problem`. |
| `authors` | string | no | Author names to match. Example: `Uri Alon`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Mendeley API returns.

## Native endpoint

Through the native Mendeley API, this operation is `GET /metadata` (base URL `https://api.mendeley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/metadata-lookup.md) for the provider-specific parameters and requirements.

