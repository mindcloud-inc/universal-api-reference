# Digit.ink Universal API Examples

These examples use the MindCloud API key and Digit.ink connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Issuer Profile



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/get-issuer-profile/run', {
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
      "@context": [
        "string"
      ],
      "description": "string",
      "email": "ava@example.com",
      "id": "string",
      "image": "string",
      "name": "Ava Chen",
      "publicKey": [
        {}
      ],
      "revocationList": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Get Issuer Profile action reference](actions/get-issuer-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digitink/latest/actions/get-issuer-profile).

## Add Batch To Stack



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitink/actions/add-batch-to-stack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitink/actions/add-batch-to-stack/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackUuid": "string"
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
      "batchIds": [
        "string"
      ],
      "issuerUri": "string",
      "stackName": "Ava Chen",
      "stackUuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Batch To Stack action reference](actions/add-batch-to-stack.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/digitink/latest/actions/add-batch-to-stack).
