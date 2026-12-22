# Dolibarr: Get User By Email

Retrieves a user from Dolibarr by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-user-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-user-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-user-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Dolibarr user email address. |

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

Through the native Dolibarr API, this operation is `GET /users/email/{email}` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-by-email.md) for the provider-specific parameters and requirements.

