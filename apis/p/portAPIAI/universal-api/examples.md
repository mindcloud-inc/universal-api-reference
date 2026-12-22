# Port API AI Universal API Examples

These examples use the MindCloud API key and Port API AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Blueprints

Retrieves blueprints from Port.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/list-blueprints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/list-blueprints/run', {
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
      "blueprints": [
        {}
      ],
      "ok": true
    }
  ],
  "meta": {}
}
```

See the full [List Blueprints action reference](actions/list-blueprints.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/portAPIAI/latest/actions/list-blueprints).

## Add Action Run Log

Creates an action run log in Port.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/add-action-run-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "runId": "string",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/add-action-run-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "runId": "string",
      "message": "string"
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
      "ok": true,
      "runLog": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Action Run Log action reference](actions/add-action-run-log.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/portAPIAI/latest/actions/add-action-run-log).
