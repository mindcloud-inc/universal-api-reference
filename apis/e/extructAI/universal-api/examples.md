# Extruct AI Universal API Examples

These examples use the MindCloud API key and Extruct AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User

Retrieves the authenticated user from Extruct AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/get-user/run', {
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
      "availableCredits": 1,
      "email": "ava@example.com",
      "organizationId": {},
      "organizationIsActive": {},
      "organizationName": {},
      "organizationSlug": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User action reference](actions/get-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/extructAI/latest/actions/get-user).

## Add Input Data

Adds input data rows to a table in Extruct AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/add-input-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "rows[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/add-input-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "rows[]": [{}]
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
      "company_profile_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "data": {},
      "id": "string",
      "metadata": {},
      "parent_data": {},
      "parent_row_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Input Data action reference](actions/add-input-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/extructAI/latest/actions/add-input-data).
