# redirect.pizza Universal API Examples

These examples use the MindCloud API key and redirect.pizza connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Team Details



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-team-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-team-details/run', {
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
      "hits": {},
      "hostnames": {},
      "id": 1,
      "name": "Ava Chen",
      "users": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Team Details action reference](actions/get-team-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/redirectpizza/latest/actions/get-team-details).

## Apply Automatic DNS



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/apply-automatic-dns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/apply-automatic-dns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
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
      "output": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

See the full [Apply Automatic DNS action reference](actions/apply-automatic-dns.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/redirectpizza/latest/actions/apply-automatic-dns).
