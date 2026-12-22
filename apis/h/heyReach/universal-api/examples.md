# Hey Reach Universal API Examples

These examples use the MindCloud API key and Hey Reach connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List LinkedIn Accounts

Retrieves LinkedIn accounts from Hey Reach.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/list-linked-in-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/list-linked-in-accounts/run', {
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
      "items": [
        {}
      ],
      "totalCount": "string"
    }
  ],
  "meta": {}
}
```

See the full [List LinkedIn Accounts action reference](actions/list-linked-in-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/heyReach/latest/actions/list-linked-in-accounts).

## Add Lead Tags

Adds tags to a lead in Hey Reach.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-lead-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/add-lead-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags[]": ["string"]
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
      "newAssignedTags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Lead Tags action reference](actions/add-lead-tags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/heyReach/latest/actions/add-lead-tags).
