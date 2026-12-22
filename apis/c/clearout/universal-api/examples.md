# Clearout Universal API Examples

These examples use the MindCloud API key and Clearout connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Available Credits

Retrieves available credits from your Clearout account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run', {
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
      "availableCredits": 1,
      "credits": {
        "available": 1,
        "availableDailyVerifyLimit": "string",
        "resetDailyVerifyLimitDate": "string",
        "subs": "string",
        "total": 1
      },
      "lowCreditBalanceMinThreshold": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Available Credits action reference](actions/get-available-credits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clearout/latest/actions/get-available-credits).

## Cancel Bulk Email Finder Batch

Cancels a running bulk email finder batch in Clearout.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/cancel-bulk-email-finder-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/cancel-bulk-email-finder-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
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
      "createdOn": "string",
      "name": "Ava Chen",
      "source": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Bulk Email Finder Batch action reference](actions/cancel-bulk-email-finder-batch.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clearout/latest/actions/cancel-bulk-email-finder-batch).
