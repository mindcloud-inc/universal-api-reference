# Sonderplan: Get Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-contacts/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "client": true,
      "created": 1,
      "email1": "ava@example.com",
      "id": 1,
      "linkedOrganizationId": 1,
      "linkedResourceId": 1,
      "name": "Ava Chen",
      "type": "string",
      "uuid": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | boolean |  |
| `created` | number |  |
| `email1` | string |  |
| `id` | number |  |
| `linkedOrganizationId` | number |  |
| `linkedResourceId` | number |  |
| `name` | string |  |
| `type` | string |  |
| `uuid` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /contact` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contacts.md) for the provider-specific parameters and requirements.

