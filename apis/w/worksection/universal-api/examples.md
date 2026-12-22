# Worksection Universal API Examples

These examples use the MindCloud API key and Worksection connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Projects



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksection/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worksection/actions/list-projects/run', {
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
      "company": "string",
      "dateAdded": "string",
      "id": "string",
      "name": "Ava Chen",
      "page": "string",
      "status": "string",
      "userFrom": {},
      "userTo": {}
    }
  ],
  "meta": {}
}
```

See the full [List Projects action reference](actions/list-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/worksection/latest/actions/list-projects).

## Activate Project



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksection/actions/activate-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worksection/actions/activate-project/run', {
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
      "company": "string",
      "dateAdded": "string",
      "id": "string",
      "name": "Ava Chen",
      "page": "string",
      "status": "string",
      "userFrom": {},
      "userTo": {}
    }
  ],
  "meta": {}
}
```

See the full [Activate Project action reference](actions/activate-project.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/worksection/latest/actions/activate-project).
