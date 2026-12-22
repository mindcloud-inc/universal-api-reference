# Pilvio: List App Catalog Images



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-app-catalog-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-app-catalog-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-app-catalog-images/run', {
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
      "displayName": "Ava Chen",
      "isAppCatalog": true,
      "isDefault": true,
      "osName": "Ava Chen",
      "uiPosition": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string |  |
| `isAppCatalog` | boolean |  |
| `isDefault` | boolean |  |
| `osName` | string |  |
| `uiPosition` | number |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /config/vm_images/app_catalog` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-app-catalog-images.md) for the provider-specific parameters and requirements.

