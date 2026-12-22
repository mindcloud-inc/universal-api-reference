# Nutrient Document Web Services Universal API Examples

These examples use the MindCloud API key and Nutrient Document Web Services connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Analyze Build Request

Analyzes a document build request in Nutrient Document Web Services API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parts[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/analyze-build-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parts[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Analyze Build Request action reference](actions/analyze-build-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nutrientDocumentWebServicesAPI/latest/actions/analyze-build-request).

## Add Watermark

Updates a document with watermarks in Nutrient Document Web Services API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/add-watermark/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nutrientDocumentWebServicesAPI/actions/add-watermark/run', {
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

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Watermark action reference](actions/add-watermark.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nutrientDocumentWebServicesAPI/latest/actions/add-watermark).
