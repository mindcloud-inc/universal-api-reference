# Onfleet: Get Organization Details

Retrieves your organization's details from Onfleet.

```
POST https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-organization-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onfleet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/get-organization-details/run', {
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
      "country": "string",
      "delegatees": [
        "string"
      ],
      "driverSupportEmail": "ava@example.com",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `delegatees` | array |  |
| `driverSupportEmail` | string |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native Onfleet API, this operation is `GET /organization` (base URL `https://onfleet.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-details.md) for the provider-specific parameters and requirements.

