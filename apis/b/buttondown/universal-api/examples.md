# Buttondown Universal API Examples

These examples use the MindCloud API key and Buttondown connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Newsletters

Retrieves newsletters from Buttondown.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-newsletters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/list-newsletters/run', {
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
      "count": 1,
      "next": "string",
      "previous": "string",
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Newsletters action reference](actions/list-newsletters.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/buttondown/latest/actions/list-newsletters).

## Create Draft Email

Creates a draft email in Buttondown.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/create-draft-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subject": "string",
    "body": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buttondown/actions/create-draft-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subject": "string",
      "body": "string"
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
      "absoluteUrl": "https://example.com",
      "analytics": {},
      "attachments": [
        {}
      ],
      "body": "string",
      "canonicalUrl": "https://example.com",
      "commentingMode": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "emailType": "ava@example.com",
      "featured": true,
      "filters": {},
      "id": "string",
      "image": "string",
      "metadata": {},
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "publishDate": "2026-05-07T12:00:00.000Z",
      "relatedEmailIds": [
        "ava@example.com"
      ],
      "reviewMode": "string",
      "secondaryId": 1,
      "shouldTriggerPayPerEmailBilling": true,
      "slug": "string",
      "source": "string",
      "status": "string",
      "subject": "string",
      "suppressionReason": "string",
      "template": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Draft Email action reference](actions/create-draft-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/buttondown/latest/actions/create-draft-email).
