# Metance: Get Current Company

Retrieves the current company from Metance.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-current-company/run', {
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
      "countryCode": "string",
      "id": 1,
      "logoPath": "string",
      "membersCount": 1,
      "name": "Ava Chen",
      "status": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countryCode` | string | Country code |
| `id` | number | Company ID |
| `logoPath` | string | Company logo path |
| `membersCount` | number | Member count |
| `name` | string | Company name |
| `status` | number | Company status |
| `title` | string | Company title |

## Native endpoint

Through the native Metance API, this operation is `GET /master/currentcompany` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-company.md) for the provider-specific parameters and requirements.

