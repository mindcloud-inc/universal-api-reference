# MillionVerifier Universal API Examples

These examples use the MindCloud API key and MillionVerifier connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get API Credits

Retrieves available API credits from MillionVerifier.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/get-api-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/get-api-credits/run', {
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
      "bulkCredits": 1,
      "credits": 1,
      "plan": 1,
      "renewingCredits": 1
    }
  ],
  "meta": {}
}
```

See the full [Get API Credits action reference](actions/get-api-credits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/millionVerifier/latest/actions/get-api-credits).

## Stop Verification File

Stops a verification file in MillionVerifier.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/stop-verification-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/millionVerifier/actions/stop-verification-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": 1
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
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Stop Verification File action reference](actions/stop-verification-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/millionVerifier/latest/actions/stop-verification-file).
