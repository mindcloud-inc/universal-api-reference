# OfficeMaps Universal API Examples

These examples use the MindCloud API key and OfficeMaps connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Departments

Retrieves departments from OfficeMaps with membership data.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-departments/run', {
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
      "administrators": [
        "string"
      ],
      "departmentId": "string",
      "isHidden": true,
      "managers": [
        "string"
      ],
      "members": [
        "string"
      ],
      "name": "Ava Chen",
      "parentDepartmentId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Departments action reference](actions/get-departments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/officeMaps/latest/actions/get-departments).

## Add Department Administrator

Adds an administrator to a department in OfficeMaps.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/add-department-administrator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": "string",
    "personId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/add-department-administrator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": "string",
      "personId": "string"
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
      "failure": true,
      "notFound": true,
      "success": true,
      "unauthorized": true,
      "value": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Department Administrator action reference](actions/add-department-administrator.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/officeMaps/latest/actions/add-department-administrator).
