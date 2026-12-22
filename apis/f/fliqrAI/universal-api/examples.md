# Fliqr AI Universal API Examples

These examples use the MindCloud API key and Fliqr AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Business Account Details

Retrieves business account details from Fliqr AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/get-business-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/get-business-account-details/run', {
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
      "active": true,
      "created": "string",
      "name": "Ava Chen",
      "pageId": "string",
      "totalUsers": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Business Account Details action reference](actions/get-business-account-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fliqrAI/latest/actions/get-business-account-details).

## Add Tag To Contact

Creates a tag assignment for a contact in Fliqr AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/add-tag-to-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1,
    "tagId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliqrAI/actions/add-tag-to-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1,
      "tagId": 1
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Tag To Contact action reference](actions/add-tag-to-contact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fliqrAI/latest/actions/add-tag-to-contact).
