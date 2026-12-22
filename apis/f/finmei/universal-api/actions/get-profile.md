# Finmei: Get Profile



```
POST https://connect.mindcloud.co/v2/universal/apps/finmei/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finmei `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmei/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finmei/actions/get-profile/run', {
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
      "data": {
        "address": "string",
        "businessId": "string",
        "businessTitle": "string",
        "businessType": "string",
        "companyCode": "string",
        "companyName": "Ava Chen",
        "vatCode": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.address` | string |  |
| `data.businessId` | string |  |
| `data.businessTitle` | string |  |
| `data.businessType` | string |  |
| `data.companyCode` | string |  |
| `data.companyName` | string |  |
| `data.vatCode` | string |  |

## Native endpoint

Through the native Finmei API, this operation is `GET /profile` (base URL `https://app.finmei.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

