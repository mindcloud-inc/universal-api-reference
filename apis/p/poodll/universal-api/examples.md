# Poodll Universal API Examples

These examples use the MindCloud API key and Poodll connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Site Info

Retrieves site information and services from Poodll.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poodll/actions/get-site-info/run', {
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
      "fullname": "Ava Chen",
      "functions": [
        {}
      ],
      "sitename": "Ava Chen",
      "siteurl": "https://example.com",
      "userid": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Site Info action reference](actions/get-site-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/poodll/latest/actions/get-site-info).

## Add Cohort Members

Adds members to a cohort in Poodll.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poodll/actions/add-cohort-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "members[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poodll/actions/add-cohort-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "members[]": [{}]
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
      "warnings": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Cohort Members action reference](actions/add-cohort-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/poodll/latest/actions/add-cohort-members).
