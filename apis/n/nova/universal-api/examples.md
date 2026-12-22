# Nova Universal API Examples

These examples use the MindCloud API key and Nova connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Authenticated Company



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nova/actions/get-authenticated-company/run', {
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
      "company_id": 1,
      "company_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Authenticated Company action reference](actions/get-authenticated-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nova/latest/actions/get-authenticated-company).

## Add Lead



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nova/actions/add-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_id": "28",
    "phone_number_concatenated": "+33777777777"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nova/actions/add-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_id": "28",
      "phone_number_concatenated": "+33777777777"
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
      "access_id": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "lastname": "Chen",
      "list_id": 1,
      "phone_number_concatenated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Lead action reference](actions/add-lead.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nova/latest/actions/add-lead).
