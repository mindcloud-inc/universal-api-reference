# SafetyCulture Universal API Examples

These examples use the MindCloud API key and SafetyCulture connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Groups and Organizations

Retrieves groups and organizations from SafetyCulture.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/list-groups-and-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/list-groups-and-organizations/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Groups and Organizations action reference](actions/list-groups-and-organizations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/safetyCulture/latest/actions/list-groups-and-organizations).

## Add Comment to Issue Timeline

Creates an issue timeline comment in SafetyCulture.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/add-comment-to-issue-timeline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string",
    "comment": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/add-comment-to-issue-timeline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string",
      "comment": "string"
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
      "value": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Comment to Issue Timeline action reference](actions/add-comment-to-issue-timeline.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/safetyCulture/latest/actions/add-comment-to-issue-timeline).
