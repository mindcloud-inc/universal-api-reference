# SMASHSEND Email Marketing Universal API Examples

These examples use the MindCloud API key and SMASHSEND Email Marketing connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate API Key

Validates a SMASHSEND API key and returns its details.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/validate-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/validate-api-key/run', {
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
      "displayName": "Ava Chen",
      "role": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Validate API Key action reference](actions/validate-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMASHSENDEmailMarketing/latest/actions/validate-api-key).

## Create Contact Property

Creates a new contact property in SMASHSEND.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/create-contact-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "displayName": "Ava Chen",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMASHSENDEmailMarketing/actions/create-contact-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "displayName": "Ava Chen",
      "type": "string"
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

See the full [Create Contact Property action reference](actions/create-contact-property.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sMASHSENDEmailMarketing/latest/actions/create-contact-property).
