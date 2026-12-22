# Auphonic: Get Output File Formats

Retrieves output file formats from Auphonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-output-file-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Auphonic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-output-file-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/auphonic/actions/get-output-file-formats/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Auphonic API returns.

## Native endpoint

Through the native Auphonic API, this operation is `GET /info/output_files.json` (base URL `https://auphonic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-output-file-formats.md) for the provider-specific parameters and requirements.

