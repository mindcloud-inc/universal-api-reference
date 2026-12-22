# Smarty-streets Universal API Examples

These examples use the MindCloud API key and Smarty-streets connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate US Street Address

Retrieves validated US street addresses from Smarty-streets.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-street-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "street": "1 Santa Claus Ln",
    "city": "North Pole",
    "state": "AK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/validate-us-street-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "street": "1 Santa Claus Ln",
      "city": "North Pole",
      "state": "AK"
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
      "analysis": {},
      "candidateIndex": 1,
      "components": {},
      "deliveryLine1": "string",
      "inputIndex": 1,
      "lastLine": "string",
      "metadata": {}
    }
  ],
  "meta": {}
}
```

See the full [Validate US Street Address action reference](actions/validate-us-street-address.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/smartyStreets/latest/actions/validate-us-street-address).
