# Swagger Converter Universal API Examples

These examples use the MindCloud API key and Swagger Converter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Convert Definition by URL

Retrieves a converted OpenAPI document from Swagger Converter by source URL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://petstore.swagger.io/v2/swagger.json"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://petstore.swagger.io/v2/swagger.json"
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

See the full [Convert Definition by URL action reference](actions/convert-definition-by-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/swaggerConverter/latest/actions/convert-definition-by-url).

## Convert Definition by Content

Creates a converted OpenAPI document in Swagger Converter from input content.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "specification": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swaggerConverter/actions/convert-definition-by-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "specification": {}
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

See the full [Convert Definition by Content action reference](actions/convert-definition-by-content.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/swaggerConverter/latest/actions/convert-definition-by-content).
