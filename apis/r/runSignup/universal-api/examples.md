# RunSignup Universal API Examples

These examples use the MindCloud API key and RunSignup connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Races



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/list-races/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/list-races/run', {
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

See the full [List Races action reference](actions/list-races.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/runSignup/latest/actions/list-races).

## Add or Edit Coupon



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/add-or-edit-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "raceId": "string",
    "request": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runSignup/actions/add-or-edit-coupon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "raceId": "string",
      "request": "string"
    }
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

See the full [Add or Edit Coupon action reference](actions/add-or-edit-coupon.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/runSignup/latest/actions/add-or-edit-coupon).
