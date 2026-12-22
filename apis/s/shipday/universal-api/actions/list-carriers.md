# Shipday: List Carriers

Retrieves all available carriers from Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-carriers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-carriers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-carriers/run', {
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
      "areaId": 1,
      "carrierPhoto": "string",
      "codeName": "Ava Chen",
      "companyId": 1,
      "email": "ava@example.com",
      "id": 1,
      "isActive": true,
      "isOnShift": true,
      "name": "Ava Chen",
      "personalId": "string",
      "phoneNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `areaId` | number | Area identifier for the carrier. |
| `carrierPhoto` | string | Carrier photo URL. |
| `codeName` | string | Optional code name assigned to the carrier. |
| `companyId` | number | Company identifier for the carrier. |
| `email` | string | Carrier email address. |
| `id` | number | Unique identifier for the carrier. |
| `isActive` | boolean | Whether the carrier is active. |
| `isOnShift` | boolean | Whether the carrier is currently on shift. |
| `name` | string | Full name of the carrier. |
| `personalId` | string | Internal personal ID associated with the carrier. |
| `phoneNumber` | string | Carrier phone number. |

## Native endpoint

Through the native Shipday API, this operation is `GET /carriers` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-carriers.md) for the provider-specific parameters and requirements.

