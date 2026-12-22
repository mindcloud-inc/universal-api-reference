# Mekari Qontak Universal API Examples

These examples use the MindCloud API key and Mekari Qontak connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Contact Fields

Retrieves contact fields from Mekari Qontak.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-contact-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-contact-template/run', {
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
  "data": [
    {
      "meta": {
        "developerMessage": "string",
        "errorCode": "string",
        "info": "string",
        "message": "string",
        "status": 1,
        "type": "string"
      },
      "response": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Contact Fields action reference](actions/get-contact-template.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mekariQontak/latest/actions/get-contact-template).

## Create Task Category

Creates a task category in Mekari Qontak.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/add-task-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/add-task-category/run', {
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
  "data": [
    {
      "meta": {
        "developerMessage": "string",
        "errorCode": "string",
        "info": "string",
        "message": "string",
        "status": 1,
        "type": "string"
      },
      "response": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Task Category action reference](actions/add-task-category.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mekariQontak/latest/actions/add-task-category).
