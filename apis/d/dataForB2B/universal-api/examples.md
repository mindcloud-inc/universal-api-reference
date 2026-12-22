# DataForB2B Universal API Examples

These examples use the MindCloud API key and DataForB2B connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account

Retrieves account details from DataForB2B.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/get-account/run', {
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
      "credits": 1,
      "valid": true
    }
  ],
  "meta": {}
}
```

See the full [Get Account action reference](actions/get-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataForB2B/latest/actions/get-account).

## Add Profiles To Monitor

Adds profiles to monitoring in DataForB2B.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/add-profiles-to-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileIds": [
      "https://www.linkedin.com/in/satyanadella/"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/add-profiles-to-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileIds": ["https://www.linkedin.com/in/satyanadella/"]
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
      "added": 1,
      "already_monitored": 1,
      "errors": [
        {}
      ],
      "failed": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Profiles To Monitor action reference](actions/add-profiles-to-monitor.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataForB2B/latest/actions/add-profiles-to-monitor).
