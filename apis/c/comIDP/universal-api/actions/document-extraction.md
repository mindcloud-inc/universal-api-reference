# ComIDP: Document Extraction

Creates a ComIDP job to extract structured data from documents.

```
POST https://connect.mindcloud.co/v2/universal/apps/comIDP/actions/document-extraction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ComIDP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/comIDP/actions/document-extraction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/comIDP/actions/document-extraction/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ComIDP API returns.

## Native endpoint

Through the native ComIDP API, this operation is `POST /server/v2/process/idp/documentExtract` (base URL `https://api-server.compdf.com/server/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/document-extraction.md) for the provider-specific parameters and requirements.

