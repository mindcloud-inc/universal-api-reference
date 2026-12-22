# Planyo: Get Site Info

Retrieves site information from Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-site-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-site-info/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `siteId` | number | no | Optional site ID for metasite API keys. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeExtensions": [
        {}
      ],
      "adminId": "string",
      "category": "string",
      "customResourceProperties": [
        {}
      ],
      "dateFormat": "string",
      "defaultLanguage": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "onlinePaymentSurcharge": 1,
      "photos": [
        {}
      ],
      "properties": {},
      "timezone": "string",
      "timezoneOffset": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeExtensions` | array<object> |  |
| `adminId` | string |  |
| `category` | string |  |
| `customResourceProperties` | array<object> |  |
| `dateFormat` | string |  |
| `defaultLanguage` | string |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `onlinePaymentSurcharge` | number |  |
| `photos` | array<object> |  |
| `properties` | object |  |
| `timezone` | string |  |
| `timezoneOffset` | string |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site-info.md) for the provider-specific parameters and requirements.

