# Lightfunnels: Update Account Pixels



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-account-pixels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-account-pixels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-account-pixels/run', {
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
      "updateAccount": {
        "facebookPixels": [
          {
            "label": "string",
            "value": "string"
          }
        ],
        "snapchatPixels": [
          {}
        ],
        "tiktokPixels": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `updateAccount` | object | Updated account settings. |
| `updateAccount.facebookPixels` | array<object> | Facebook pixels. |
| `updateAccount.facebookPixels[].label` | string | Pixel label. |
| `updateAccount.facebookPixels[].value` | string | Pixel value. |
| `updateAccount.snapchatPixels` | array<object> | Snapchat pixels. |
| `updateAccount.tiktokPixels` | array<object> | TikTok pixels. |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-account-pixels.md) for the provider-specific parameters and requirements.

