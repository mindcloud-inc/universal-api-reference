# Peggy Pay Universal API Examples

These examples use the MindCloud API key and Peggy Pay connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Authorize API Key

Retrieves an access token from Peggy Pay.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/authorize-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/authorize-api-key/run', {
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
      "Token": "string"
    }
  ],
  "meta": {}
}
```

See the full [Authorize API Key action reference](actions/authorize-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/peggyPay/latest/actions/authorize-api-key).

## Add Submission Item

Updates a Peggy Pay submission by adding an item.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/add-submission-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hash": "abc123submissionhash",
    "itemKey": "externalReference",
    "itemLabel": "External reference",
    "itemValue": "ORD-1001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/add-submission-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hash": "abc123submissionhash",
      "itemKey": "externalReference",
      "itemLabel": "External reference",
      "itemValue": "ORD-1001"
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
      "data": {},
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Submission Item action reference](actions/add-submission-item.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/peggyPay/latest/actions/add-submission-item).
