# MailerSend Universal API Examples

These examples use the MindCloud API key and MailerSend connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Messages



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/list-messages/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/list-messages/run', {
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
  "data": [
    {
      "createdAt": "string",
      "id": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Messages action reference](actions/list-messages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailerSend/latest/actions/list-messages).

## Add Domain



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/add-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerSend/actions/add-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "can": {},
      "dkim": true,
      "domainSettings": {},
      "id": "string",
      "isBeingVerified": true,
      "isCustomLinksAvailable": true,
      "isDnsActive": true,
      "isTrialDomain": true,
      "isVerified": true,
      "name": "Ava Chen",
      "showDkimInfo": true,
      "spf": true,
      "totals": [
        {}
      ],
      "tracking": true
    }
  ],
  "meta": {}
}
```

See the full [Add Domain action reference](actions/add-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailerSend/latest/actions/add-domain).
