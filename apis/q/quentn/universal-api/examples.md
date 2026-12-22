# Quentn Universal API Examples

These examples use the MindCloud API key and Quentn connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Contact Comments



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "123"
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
      "comments": [
        {}
      ],
      "limit": 1,
      "numberComments": "string",
      "numberRanges": 1,
      "range": 1,
      "sort": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Contact Comments action reference](actions/list-contact-comments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/quentn/latest/actions/list-contact-comments).

## Add Contact Comment



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/add-contact-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "123",
    "comment": "Reached out after webinar signup"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/add-contact-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "123",
      "comment": "Reached out after webinar signup"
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
      "commentId": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Contact Comment action reference](actions/add-contact-comment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/quentn/latest/actions/add-contact-comment).
