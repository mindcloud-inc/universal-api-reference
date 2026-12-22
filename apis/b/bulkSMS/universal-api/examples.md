# BulkSMS Universal API Examples

These examples use the MindCloud API key and BulkSMS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves your account profile from BulkSMS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run', {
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
      "commerce": {},
      "company": {},
      "created": "2026-05-07T12:00:00.000Z",
      "credits": {},
      "id": "string",
      "originAddresses": {},
      "quota": {},
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bulkSMS/latest/actions/get-profile).

## Create Attachment Upload URL

Creates a signed BulkSMS attachment upload URL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/create-attachment-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileExtension": "string",
    "mediaType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/create-attachment-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileExtension": "string",
      "mediaType": "string"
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
      "fetchUrl": "https://example.com",
      "fields": [
        {}
      ],
      "putUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Attachment Upload URL action reference](actions/create-attachment-upload-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bulkSMS/latest/actions/create-attachment-upload-url).
