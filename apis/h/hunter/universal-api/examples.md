# Hunter Universal API Examples

These examples use the MindCloud API key and Hunter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Information



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hunter/actions/get-account-information/run', {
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
      "calls": {},
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "planLevel": 1,
      "planName": "Ava Chen",
      "requests": {},
      "resetDate": "string",
      "teamId": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Account Information action reference](actions/get-account-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hunter/latest/actions/get-account-information).

## Add Sequence Recipient



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/add-sequence-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hunter/actions/add-sequence-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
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
      "recipientsAdded": 1,
      "skippedRecipients": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Sequence Recipient action reference](actions/add-sequence-recipient.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hunter/latest/actions/add-sequence-recipient).
