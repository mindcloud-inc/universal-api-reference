# Abstract IBAN Validator Universal API Examples

These examples use the MindCloud API key and Abstract IBAN Validator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate IBAN



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractIBANValidator/actions/validate-iban/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "iban": "BE71096123456769"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abstractIBANValidator/actions/validate-iban/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "iban": "BE71096123456769"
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
      "iban": "string",
      "isValid": true
    }
  ],
  "meta": {}
}
```

See the full [Validate IBAN action reference](actions/validate-iban.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abstractIBANValidator/latest/actions/validate-iban).
