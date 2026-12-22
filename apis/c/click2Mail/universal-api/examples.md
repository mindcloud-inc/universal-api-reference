# Click2Mail Universal API Examples

These examples use the MindCloud API key and Click2Mail connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Credit Balance

Retrieves the credit balance from Click2Mail.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/check-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/check-credit-balance/run', {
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Credit Balance action reference](actions/check-credit-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/click2Mail/latest/actions/check-credit-balance).

## Accept Proof

Accepts a proof for a Click2Mail job.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/accept-proof/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "acceptId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/accept-proof/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "acceptId": "string"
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

See the full [Accept Proof action reference](actions/accept-proof.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/click2Mail/latest/actions/accept-proof).
