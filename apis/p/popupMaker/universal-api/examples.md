# Popup Maker Universal API Examples

These examples use the MindCloud API key and Popup Maker connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Connect Account and List Popups

Retrieves connected account details and popups from Popup Maker.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/popupMaker/actions/connect-account-and-list-popups/run', {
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
      "isAuthenticate": true,
      "popups": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Connect Account and List Popups action reference](actions/connect-account-and-list-popups.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/popupMaker/latest/actions/connect-account-and-list-popups).
