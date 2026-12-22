# ConvertHub Universal API Examples

These examples use the MindCloud API key and ConvertHub connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Details

Retrieves account credits and plan details from ConvertHub.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run', {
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
      "credits_remaining": 1,
      "plan": {
        "credits": 1,
        "file_size_limit": 1,
        "file_size_limit_mb": 1,
        "name": "Ava Chen",
        "price": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Get Account Details action reference](actions/get-account-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/convertHub/latest/actions/get-account-details).

## Complete Chunked Upload

Completes a chunked upload and starts conversion in ConvertHub.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/complete-chunked-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "upload_987f6543-a21b-98c7-d654-321098765432"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/complete-chunked-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "upload_987f6543-a21b-98c7-d654-321098765432"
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
      "job_id": "string",
      "links": {
        "cancel": "https://example.com",
        "status": "https://example.com"
      },
      "message": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Complete Chunked Upload action reference](actions/complete-chunked-upload.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/convertHub/latest/actions/complete-chunked-upload).
