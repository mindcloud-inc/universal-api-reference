# Bouncify Universal API Examples

These examples use the MindCloud API key and Bouncify connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credit Balance

Retrieves credit balance information from Bouncify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run', {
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
      "creditsInfo": {
        "creditsRemaining": 1,
        "paygCredit": 1,
        "subscriptionCredit": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Get Credit Balance action reference](actions/get-credit-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bouncify/latest/actions/get-credit-balance).

## Start Verifying Bulk List

Starts verifying a bulk email list in Bouncify.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/start-verifying-bulk-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/start-verifying-bulk-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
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
      "jobId": "string",
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Start Verifying Bulk List action reference](actions/start-verifying-bulk-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bouncify/latest/actions/start-verifying-bulk-list).
