# TextingHouse Universal API Examples

These examples use the MindCloud API key and TextingHouse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credit Balance

Retrieves the current TextingHouse credit balance.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/get-credit-balance/run', {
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
      "creditBalance": 1,
      "rawResponse": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Credit Balance action reference](actions/get-credit-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/textingHouse/latest/actions/get-credit-balance).

## Send Commercial SMS

Creates a commercial SMS in TextingHouse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/send-commercial-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "to": "33628000000",
    "txt": "ACME: 20% off today. Reply STOP to opt out."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textingHouse/actions/send-commercial-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "to": "33628000000",
      "txt": "ACME: 20% off today. Reply STOP to opt out."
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
      "apiMessageId": "string",
      "rawResponse": "string"
    }
  ],
  "meta": {}
}
```

See the full [Send Commercial SMS action reference](actions/send-commercial-sms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/textingHouse/latest/actions/send-commercial-sms).
