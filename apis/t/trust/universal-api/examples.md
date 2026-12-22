# Trust Universal API Examples

These examples use the MindCloud API key and Trust connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Workspaces

Retrieves workspaces from Trust.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-workspaces/run', {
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
      "registeredWorkspaces": [
        "string"
      ],
      "workspaceDetails": [
        {
          "name": "Ava Chen",
          "website": "string",
          "workspaceId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Workspaces action reference](actions/list-workspaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trust/latest/actions/list-workspaces).

## Assign Testimonial To Widget

Assigns a testimonial to a Trust widget.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trust/actions/assign-testimonial-to-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "widgetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trust/actions/assign-testimonial-to-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "widgetId": "string"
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
      "id": "string",
      "widgetId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Assign Testimonial To Widget action reference](actions/assign-testimonial-to-widget.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/trust/latest/actions/assign-testimonial-to-widget).
