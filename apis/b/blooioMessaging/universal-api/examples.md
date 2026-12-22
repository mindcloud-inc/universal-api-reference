# Blooio Messaging Universal API Examples

These examples use the MindCloud API key and Blooio Messaging connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Authentication Context

Retrieves the current authentication context from Blooio Messaging.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/get-current-authentication-context/run', {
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
      "apiKey": "string",
      "authType": "string",
      "devices": [
        {}
      ],
      "integrationDetails": {},
      "metadata": {},
      "organization": {},
      "organizationId": "string",
      "usage": {},
      "valid": true
    }
  ],
  "meta": {}
}
```

See the full [Get Current Authentication Context action reference](actions/get-current-authentication-context.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blooioMessaging/latest/actions/get-current-authentication-context).

## Add Contact Tags

Adds tags to a contact in Blooio Messaging.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/add-contact-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blooioMessaging/actions/add-contact-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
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
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Contact Tags action reference](actions/add-contact-tags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blooioMessaging/latest/actions/add-contact-tags).
