# Metance: Get Current Session

Retrieves the current session from Metance.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-session/run', {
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
      "departmentName": "Ava Chen",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departmentName` | string | Department name |
| `email` | string | Member email |
| `id` | number | Member ID |
| `name` | string | Member name |
| `title` | string | Member title |

## Native endpoint

Through the native Metance API, this operation is `GET /master/currentsession` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-session.md) for the provider-specific parameters and requirements.

