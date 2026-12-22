# GoCanvas Universal API Examples

These examples use the MindCloud API key and GoCanvas connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/get-current-user/run', {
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
      "companyId": 1,
      "companyName": "Ava Chen",
      "country": "string",
      "createdAt": "string",
      "defaultDepartmentId": 1,
      "defaultDepartmentName": "Ava Chen",
      "defaultDepartmentRole": "string",
      "enabled": true,
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "login": "string",
      "phone": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goCanvas/latest/actions/get-current-user).

## Add User to Department



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/add-user-to-department/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "departmentId": 1,
    "userId": 1,
    "departmentRole": "department_admin"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/add-user-to-department/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "departmentId": 1,
      "userId": 1,
      "departmentRole": "department_admin"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add User to Department action reference](actions/add-user-to-department.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goCanvas/latest/actions/add-user-to-department).
