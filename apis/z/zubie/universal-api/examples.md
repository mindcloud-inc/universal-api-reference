# Zubie Universal API Examples

These examples use the MindCloud API key and Zubie connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User Profile

Retrieves the current user profile from Zubie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/get-current-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/get-current-user-profile/run', {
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
      "account_key": "string",
      "account_role": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "key": "string",
      "last_name": "Chen",
      "preferred_locale": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User Profile action reference](actions/get-current-user-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zubie/latest/actions/get-current-user-profile).

## Apply Group Memberships

Applies group memberships in Zubie.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/apply-group-memberships/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "action": "string",
    "group_keys[]": [
      "string"
    ],
    "member_keys[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/apply-group-memberships/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "action": "string",
      "group_keys[]": ["string"],
      "member_keys[]": ["string"]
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
      "action": "string",
      "group_keys": [
        "string"
      ],
      "member_keys": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

See the full [Apply Group Memberships action reference](actions/apply-group-memberships.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zubie/latest/actions/apply-group-memberships).
