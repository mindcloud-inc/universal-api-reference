# Skribble Sign Universal API Examples

These examples use the MindCloud API key and Skribble Sign connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get System Health

Retrieves system health from Skribble Sign.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-system-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-system-health/run', {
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
      "groups": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get System Health action reference](actions/get-system-health.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/skribbleSign/latest/actions/get-system-health).

## Add Signature Request Attachment

Adds an attachment to a signature request in Skribble Sign.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/add-signature-request-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureRequestId": "string",
    "filename": "Ava Chen",
    "contentType": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/add-signature-request-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureRequestId": "string",
      "filename": "Ava Chen",
      "contentType": "string",
      "content": "string"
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
      "content_type": "string",
      "filename": "Ava Chen",
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Signature Request Attachment action reference](actions/add-signature-request-attachment.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/skribbleSign/latest/actions/add-signature-request-attachment).
