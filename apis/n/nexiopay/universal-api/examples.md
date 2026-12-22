# Nexiopay Universal API Examples

These examples use the MindCloud API key and Nexiopay connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Who am I



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/who-am-i/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/who-am-i/run', {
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
      "accessRights": {},
      "accountId": "string",
      "accountType": "string",
      "businessLegalName": "Ava Chen",
      "cognitoSub": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateLastModified": "2026-05-07T12:00:00.000Z",
      "enabled": true,
      "firstName": "Ava",
      "isApiUser": true,
      "lastName": "Chen",
      "payoutAccessRights": {},
      "phone": "string",
      "userName": "ava@example.com"
    }
  ],
  "meta": {}
}
```

See the full [Who am I action reference](actions/who-am-i.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nexiopay/latest/actions/who-am-i).

## Capture a transaction



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/capture-a-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/capture-a-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "data": {}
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
      "amount": 1,
      "currency": "string",
      "id": "string",
      "merchantId": "string",
      "message": "string",
      "transactionStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Capture a transaction action reference](actions/capture-a-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nexiopay/latest/actions/capture-a-transaction).
