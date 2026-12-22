# InstantCard Universal API Examples

These examples use the MindCloud API key and InstantCard connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get My Profile

Retrieves the authenticated user profile from InstantCard.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/get-my-profile/run', {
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
      "email": "ava@example.com",
      "id": 1,
      "organization": {
        "organizationId": 1,
        "organizationName": "Ava Chen"
      },
      "organizationId": 1,
      "organizationName": "Ava Chen",
      "settings": {
        "fullName": "Ava Chen",
        "notifications": {
          "orderConfirmation": true,
          "orderPrintedConfirmation": true
        },
        "pageSize": 1,
        "showPhoto": true
      }
    }
  ],
  "meta": {}
}
```

See the full [Get My Profile action reference](actions/get-my-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instantCard/latest/actions/get-my-profile).

## Add Cards To Print Job

Updates an existing print job in InstantCard by adding cards.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/add-cards-to-print-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": 1,
    "id": 1,
    "cardIds": "3096409,3145927"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/add-cards-to-print-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": 1,
      "id": 1,
      "cardIds": "3096409,3145927"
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
      "address": {},
      "address_id": 1,
      "created_at": "string",
      "extract": {},
      "id": 1,
      "list_users": [
        {}
      ],
      "organization": {},
      "status": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Cards To Print Job action reference](actions/add-cards-to-print-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instantCard/latest/actions/add-cards-to-print-job).
