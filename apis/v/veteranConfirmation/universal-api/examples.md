# Veteran Confirmation Universal API Examples

These examples use the MindCloud API key and Veteran Confirmation connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Confirm Veteran Status



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veteranConfirmation/actions/confirm-veteran-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Alfredo",
    "lastName": "Armstrong",
    "birthDate": "1993-06-08",
    "streetAddressLine1": "17020 Tortoise St",
    "city": "Round Rock",
    "state": "TX",
    "zipCode": "78664",
    "country": "USA"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veteranConfirmation/actions/confirm-veteran-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Alfredo",
      "lastName": "Armstrong",
      "birthDate": "1993-06-08",
      "streetAddressLine1": "17020 Tortoise St",
      "city": "Round Rock",
      "state": "TX",
      "zipCode": "78664",
      "country": "USA"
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
      "id": {},
      "notConfirmedReason": "string",
      "veteranStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Confirm Veteran Status action reference](actions/confirm-veteran-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/veteranConfirmation/latest/actions/confirm-veteran-status).
