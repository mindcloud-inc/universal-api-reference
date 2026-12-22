# Encodian - Utilities Universal API Examples

These examples use the MindCloud API key and Encodian - Utilities connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Utilities - Array Add Items



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-array-add-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": "string",
    "items": "string",
    "itemPosition": "Last"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-array-add-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": "string",
      "items": "string",
      "itemPosition": "Last"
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
      "errors": [
        "string"
      ],
      "httpStatusCode": 1,
      "httpStatusMessage": "string",
      "operationId": "string",
      "operationStatus": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Utilities - Array Add Items action reference](actions/utilities-array-add-items.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/encodianUtilities/latest/actions/utilities-array-add-items).

## Utilities - Create GUID



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-create-guid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "case": "Lower"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianUtilities/actions/utilities-create-guid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "case": "Lower"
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
      "errors": [
        "string"
      ],
      "httpStatusCode": 1,
      "httpStatusMessage": "string",
      "operationId": "string",
      "operationStatus": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Utilities - Create GUID action reference](actions/utilities-create-guid.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/encodianUtilities/latest/actions/utilities-create-guid).
