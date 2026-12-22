# Dolibarr: List Users

Retrieves a list of users from Dolibarr.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "admin": "string",
      "datec": 1,
      "datelastlogin": 1,
      "email": "ava@example.com",
      "employee": "string",
      "entity": "string",
      "firstname": "Ava",
      "id": "string",
      "lastname": "Chen",
      "login": "string",
      "ref": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin` | string | Admin flag. |
| `datec` | number | Creation timestamp. |
| `datelastlogin` | number | Last login timestamp. |
| `email` | string | User email address. |
| `employee` | string | Employee flag. |
| `entity` | string | Dolibarr entity id. |
| `firstname` | string | User first name. |
| `id` | string | Dolibarr user id. |
| `lastname` | string | User last name. |
| `login` | string | User login. |
| `ref` | string | Dolibarr user reference. |
| `status` | string | User status. |

## Native endpoint

Through the native Dolibarr API, this operation is `GET /users` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

