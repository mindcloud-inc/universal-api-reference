# Rijksmuseum Universal API Examples

These examples use the MindCloud API key and Rijksmuseum connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Dublin Core Object Metadata



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "metadataObjectId": "200107928"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "metadataObjectId": "200107928"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "@context": {},
      "@id": "string",
      "@type": "string",
      "creator": {},
      "date": "string",
      "description": "string",
      "identifier": "string",
      "relation": {},
      "rights": {},
      "subject": [
        {}
      ],
      "title": "string",
      "type": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Dublin Core Object Metadata action reference](actions/get-dublin-core-object-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rijksmuseum/latest/actions/get-dublin-core-object-metadata).
