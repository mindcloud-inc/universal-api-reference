# Dynosend Universal API Examples

These examples use the MindCloud API key and Dynosend connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Blacklist

Checks whether a contact is blacklisted in Dynosend.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynosend/actions/check-blacklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynosend/actions/check-blacklist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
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
      "blacklist_time": "2026-05-07T12:00:00.000Z",
      "blacklisted": true,
      "email": "ava@example.com",
      "reason": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Blacklist action reference](actions/check-blacklist.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynosend/latest/actions/check-blacklist).

## Add Contact Tags by Email

Adds tags to a Dynosend contact by email address.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynosend/actions/add-contact-tags-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audienceUid": "string",
    "email": "ava@example.com",
    "tag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dynosend/actions/add-contact-tags-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audienceUid": "string",
      "email": "ava@example.com",
      "tag": "string"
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

See the full [Add Contact Tags by Email action reference](actions/add-contact-tags-by-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dynosend/latest/actions/add-contact-tags-by-email).
