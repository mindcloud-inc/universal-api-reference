# Salesrobot Universal API Examples

These examples use the MindCloud API key and Salesrobot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List LinkedIn Accounts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/list-linked-in-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/list-linked-in-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [List LinkedIn Accounts action reference](actions/list-linked-in-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/salesrobot/latest/actions/list-linked-in-accounts).

## Add Campaign Sequence Steps



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/add-campaign-sequence-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/add-campaign-sequence-steps/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Add Campaign Sequence Steps action reference](actions/add-campaign-sequence-steps.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/salesrobot/latest/actions/add-campaign-sequence-steps).
