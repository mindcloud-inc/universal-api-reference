# MindMe Universal API Examples

These examples use the MindCloud API key and MindMe connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Access Token

Retrieves an access token from MindMe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/get-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/get-access-token/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Access Token action reference](actions/get-access-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mindMe/latest/actions/get-access-token).

## Add Contacts To Sequence

Adds contacts to a sequence in MindMe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/add-contacts-to-sequence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/add-contacts-to-sequence/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Add Contacts To Sequence action reference](actions/add-contacts-to-sequence.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mindMe/latest/actions/add-contacts-to-sequence).
