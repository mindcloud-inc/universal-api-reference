# turboSMTP Universal API Examples

These examples use the MindCloud API key and turboSMTP connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Countries

Retrieves available countries from your turboSMTP account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run', {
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
      "": [
        {
          "currency": "string",
          "flag": "string",
          "iso_code": "string",
          "name": "Ava Chen",
          "phonecode": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Countries action reference](actions/list-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/turboSMTP/latest/actions/list-countries).

## Create Alert

Creates a new alert in turboSMTP.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/create-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "turbosmtp-alert-attempt2@example.com",
    "percentage": "80"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/create-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "turbosmtp-alert-attempt2@example.com",
      "percentage": "80"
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
      "email": "ava@example.com",
      "id": 1,
      "percentage": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Alert action reference](actions/create-alert.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/turboSMTP/latest/actions/create-alert).
