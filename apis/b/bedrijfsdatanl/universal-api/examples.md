# Bedrijfsdata.nl Universal API Examples

These examples use the MindCloud API key and Bedrijfsdata.nl connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Password Exposure



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/check-password-exposure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/check-password-exposure/run', {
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
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "monthlyCredits": 1,
      "password": {
        "found": 1,
        "message": "string",
        "success": 1,
        "wrongPassword": 1
      },
      "product": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check Password Exposure action reference](actions/check-password-exposure.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bedrijfsdatanl/latest/actions/check-password-exposure).
