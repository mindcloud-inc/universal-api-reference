# RightSignature Universal API Examples

These examples use the MindCloud API key and RightSignature connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Me

Retrieves the authenticated RightSignature user profile.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run', {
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
      "avatarUrl": "https://example.com",
      "cancellationDate": "string",
      "canSendDocuments": true,
      "company": "string",
      "email": "ava@example.com",
      "id": "string",
      "isGracePeriod": true,
      "name": "Ava Chen",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Me action reference](actions/get-me.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rightSignature/latest/actions/get-me).

## Add Or Update Reusable Template Tags

Adds or updates tags on a RightSignature reusable template.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/add-or-update-reusable-template-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tags": {},
    "tags.tagName": "Ava Chen",
    "reusableTemplateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/add-or-update-reusable-template-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tags": {},
      "tags.tagName": "Ava Chen",
      "reusableTemplateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Or Update Reusable Template Tags action reference](actions/add-or-update-reusable-template-tags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rightSignature/latest/actions/add-or-update-reusable-template-tags).
