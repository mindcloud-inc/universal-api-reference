# ProductLift Universal API Examples

These examples use the MindCloud API key and ProductLift connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Portal



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productLift/actions/get-portal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productLift/actions/get-portal/run', {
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
      "editorType": "string",
      "guid": "string",
      "inviteMessage": "string",
      "jiraDomainUrl": "https://example.com",
      "jiraEnabled": true,
      "localization": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Portal action reference](actions/get-portal.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/productLift/latest/actions/get-portal).

## Add User To Group



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productLift/actions/add-user-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productLift/actions/add-user-to-group/run', {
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
      "group": "string",
      "success": true,
      "user": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add User To Group action reference](actions/add-user-to-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/productLift/latest/actions/add-user-to-group).
