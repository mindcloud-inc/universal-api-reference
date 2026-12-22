# IgniSign Universal API Examples

These examples use the MindCloud API key and IgniSign connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Application Context



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-application-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-application-context/run', {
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
      "_createdAt": "string",
      "appId": "string",
      "appName": "Ava Chen",
      "appType": "string",
      "config": {},
      "envSettings": {},
      "ignisignApiVersion": "string",
      "orgId": "string",
      "settings": {},
      "signatureProfiles": {},
      "signerProfiles": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Application Context action reference](actions/get-application-context.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/igniSign/latest/actions/get-application-context).

## Close Signature Request



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/close-signature-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/close-signature-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureRequestId": "string"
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
      "signatureRequestId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Close Signature Request action reference](actions/close-signature-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/igniSign/latest/actions/close-signature-request).
