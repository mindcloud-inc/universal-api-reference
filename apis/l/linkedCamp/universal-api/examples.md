# LinkedCamp Universal API Examples

These examples use the MindCloud API key and LinkedCamp connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account API Token



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-account-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountEmail": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/get-account-api-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountEmail": "ava@example.com"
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
      "message": "string",
      "success": true,
      "token": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account API Token action reference](actions/get-account-api-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/linkedCamp/latest/actions/get-account-api-token).

## Add Blacklist Entry



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/add-blacklist-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "string",
    "type": "string",
    "linkedInAccountEmail": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedCamp/actions/add-blacklist-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "string",
      "type": "string",
      "linkedInAccountEmail": "ava@example.com"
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
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Blacklist Entry action reference](actions/add-blacklist-entry.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/linkedCamp/latest/actions/add-blacklist-entry).
