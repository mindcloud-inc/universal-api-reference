# Loopy Loyalty: Get Strip Image By Image Configuration



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-strip-image-by-image-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-strip-image-by-image-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-strip-image-by-image-configuration/run', {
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
| `width` | number | no | Image width. |
| `height` | number | no | Image height. |
| `padding` | number | no | Padding. |
| `totalStamps` | number | no | Total number of stamps. |
| `stampImage` | string | no | Stamp image template ID. |
| `unstampImage` | string | no | Unstamped image template ID. |
| `imageType` | string | no | Image type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "length": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `length` | number | Payload length of the rendered strip image response. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /images` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-strip-image-by-image-configuration.md) for the provider-specific parameters and requirements.

