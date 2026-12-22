# HR Partner: List Employee Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-employee-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-employee-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-employee-contacts/run', {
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
      "details": "string",
      "employee": {},
      "id": 1,
      "information": "string",
      "isEmergency": true,
      "isPrimary": true,
      "isPublic": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | string |  |
| `employee` | object |  |
| `id` | number |  |
| `information` | string |  |
| `isEmergency` | boolean |  |
| `isPrimary` | boolean |  |
| `isPublic` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /contacts` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employee-contacts.md) for the provider-specific parameters and requirements.

