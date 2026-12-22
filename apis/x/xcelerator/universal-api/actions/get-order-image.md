# Xcelerator: Get Order Image

Get order Image

```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderTrackingId": "string",
    "imageType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderTrackingId": "string",
      "imageType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderTrackingId` | string | yes |  |
| `imageType` | list<string> | yes | Type of the Image |
| `documentGuid` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Xcelerator API returns.

## Native endpoint

Through the native Xcelerator API, this operation is `GET v4/Order/GetOrderImage` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-image.md) for the provider-specific parameters and requirements.

