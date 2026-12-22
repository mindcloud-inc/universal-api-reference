# HR Partner: List Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/list-assets/run', {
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
      "assetIdentifier": "string",
      "assetType": "string",
      "description": "string",
      "employee": {},
      "id": 1,
      "inDate": "2026-05-07T12:00:00.000Z",
      "outDate": "2026-05-07T12:00:00.000Z",
      "serialNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetIdentifier` | string |  |
| `assetType` | string |  |
| `description` | string |  |
| `employee` | object |  |
| `id` | number |  |
| `inDate` | date |  |
| `outDate` | date |  |
| `serialNumber` | string |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /assets` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

