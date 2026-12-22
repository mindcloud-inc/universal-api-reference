# UniOne Universal API Examples

These examples use the MindCloud API key and UniOne connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get System Info

Retrieves account and usage details from UniOne.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run', {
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
      "accounting": {
        "emailsIncluded": 1,
        "emailsSent": 1,
        "periodEnd": "string",
        "periodStart": "string",
        "validationsIncluded": 1,
        "validationsUsed": 1
      },
      "email": "ava@example.com",
      "status": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

See the full [Get System Info action reference](actions/get-system-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uniOne/latest/actions/get-system-info).

## Add Suppression

Adds an email address to UniOne's suppression list.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/add-suppression/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "wizard-suppression-20260402@mindcloud.co",
    "cause": "unsubscribed"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/add-suppression/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "wizard-suppression-20260402@mindcloud.co",
      "cause": "unsubscribed"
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

See the full [Add Suppression action reference](actions/add-suppression.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uniOne/latest/actions/add-suppression).
