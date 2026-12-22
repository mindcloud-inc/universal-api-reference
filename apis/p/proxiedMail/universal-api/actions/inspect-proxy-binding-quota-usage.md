# ProxiedMail: Inspect Proxy Binding Quota Usage



```
POST https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/inspect-proxy-binding-quota-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxiedMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/inspect-proxy-binding-quota-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/inspect-proxy-binding-quota-usage/run', {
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
      "attributes": {
        "callbackUrl": "https://example.com",
        "createdAt": "string",
        "deliveryMethod": 1,
        "description": "string",
        "isBrowsable": true,
        "proxyAddress": "string",
        "realAddresses": {
          "stage3CreateB20260330@int": {
            "proxiedmail": {
              "com": {
                "confirmationRequestShown": true,
                "isEnabled": true,
                "isVerified": true,
                "verificationType": 1
              }
            }
          }
        },
        "receivedEmails": 1,
        "type": 1,
        "updatedAt": "string",
        "wildcardAutoCreateOn": {}
      },
      "id": "string",
      "relationships": {
        "user": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.callbackUrl` | string |  |
| `attributes.createdAt` | string |  |
| `attributes.deliveryMethod` | number |  |
| `attributes.description` | string |  |
| `attributes.isBrowsable` | boolean |  |
| `attributes.proxyAddress` | string |  |
| `attributes.realAddresses.stage3CreateB20260330@int.proxiedmail.com.confirmationRequestShown` | boolean |  |
| `attributes.realAddresses.stage3CreateB20260330@int.proxiedmail.com.isEnabled` | boolean |  |
| `attributes.realAddresses.stage3CreateB20260330@int.proxiedmail.com.isVerified` | boolean |  |
| `attributes.realAddresses.stage3CreateB20260330@int.proxiedmail.com.verificationType` | number |  |
| `attributes.receivedEmails` | number |  |
| `attributes.type` | number |  |
| `attributes.updatedAt` | string |  |
| `attributes.wildcardAutoCreateOn` | object |  |
| `id` | string |  |
| `relationships.user.data.id` | string |  |
| `relationships.user.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ProxiedMail API, this operation is `GET /proxy-bindings` (base URL `https://proxiedmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/inspect-proxy-binding-quota-usage.md) for the provider-specific parameters and requirements.

