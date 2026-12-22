# Yeti Snow: Get User Store Dataprovider



```
POST https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-user-store-dataprovider/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yeti Snow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-user-store-dataprovider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yetiSnow/actions/get-user-store-dataprovider/run', {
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
      "countries": [
        {}
      ],
      "phone_types": [
        {}
      ],
      "provinces": [
        {}
      ],
      "timezones": [
        {}
      ],
      "user_types": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countries` | array<object> |  |
| `phone_types` | array<object> |  |
| `provinces` | array<object> |  |
| `timezones` | array<object> |  |
| `user_types` | array<object> |  |

## Native endpoint

Through the native Yeti Snow API, this operation is `GET user/store_dataprovider` (base URL `https://sandbox_api.yetisoftware.com/api/en/public_access/1715`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-store-dataprovider.md) for the provider-specific parameters and requirements.

