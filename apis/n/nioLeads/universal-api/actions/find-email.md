# NioLeads: Find Email

Finds a business email in NioLeads by name and domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/nioLeads/actions/find-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NioLeads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nioLeads/actions/find-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstname": "Ava",
    "lastname": "Chen",
    "domainOrCompany": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nioLeads/actions/find-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstname": "Ava",
      "lastname": "Chen",
      "domainOrCompany": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstname` | string | yes | Person's first name |
| `lastname` | string | yes | Person's last name |
| `domainOrCompany` | string | yes | Email domain or company name |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Business email address returned for the requested person when found. |
| `message` | string | Provider message describing the lookup result. |
| `status` | string | Lookup status returned by NioLeads. |

## Native endpoint

Through the native NioLeads API, this operation is `POST /find_email` (base URL `https://v2.nioleads.com/api/openapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-email.md) for the provider-specific parameters and requirements.

