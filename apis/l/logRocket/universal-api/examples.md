# LogRocket Universal API Examples

These examples use the MindCloud API key and LogRocket connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Highlights Result



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/get-highlights-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "highlights request id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/get-highlights-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "highlights request id"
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
      "appID": "string",
      "requestID": "string",
      "result": {
        "highlights": "string",
        "sessions": [
          {
            "highlights": "string",
            "recordingID": "string",
            "sessionID": 1
          }
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Highlights Result action reference](actions/get-highlights-result.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/logRocket/latest/actions/get-highlights-result).

## Request User Highlights



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/request-user-highlights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/request-user-highlights/run', {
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
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Request User Highlights action reference](actions/request-user-highlights.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/logRocket/latest/actions/request-user-highlights).
