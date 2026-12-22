# ArcSite Universal API Examples

These examples use the MindCloud API key and ArcSite connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Proposal Templates

Retrieves proposal templates from your ArcSite organization.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/list-proposal-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/list-proposal-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Proposal Templates action reference](actions/list-proposal-templates.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/arcSite/latest/actions/list-proposal-templates).

## Add Project Collaborators

Adds collaborators to an existing ArcSite project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/add-project-collaborators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "collaborators[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/add-project-collaborators/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "collaborators[]": [{}]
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
      "failItems": [
        {
          "data": {
            "email": "ava@example.com",
            "role": "string"
          },
          "message": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Project Collaborators action reference](actions/add-project-collaborators.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/arcSite/latest/actions/add-project-collaborators).
