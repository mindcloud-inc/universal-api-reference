# Salesforge Universal API Examples

These examples use the MindCloud API key and Salesforge connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Contact

Retrieves a contact from Salesforge.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "wks_lxxtq91neaixc8yaiqp7w",
    "contactId": "lead_n539nxku3oq5k3w1cc5py"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "wks_lxxtq91neaixc8yaiqp7w",
      "contactId": "lead_n539nxku3oq5k3w1cc5py"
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
      "company": "string",
      "customVars": {},
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "linkedinUrl": "https://example.com",
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Contact action reference](actions/get-contact.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/salesforge/latest/actions/get-contact).

## Assign Contacts To Sequence

Assigns contacts to a sequence in Salesforge.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/assign-contacts-to-sequence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceID": "wks_989gtkhm1ir6z8hdv3gjn",
    "sequenceID": "seq_q266pc1d33ozbe3et0mes",
    "contactIds[]": "cnt_123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesforge/actions/assign-contacts-to-sequence/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceID": "wks_989gtkhm1ir6z8hdv3gjn",
      "sequenceID": "seq_q266pc1d33ozbe3et0mes",
      "contactIds[]": "cnt_123456"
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

See the full [Assign Contacts To Sequence action reference](actions/assign-contacts-to-sequence.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/salesforge/latest/actions/assign-contacts-to-sequence).
