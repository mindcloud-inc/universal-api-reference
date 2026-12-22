# DiceBear: Get Avatar Metadata



```
POST https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DiceBear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "styleName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/get-avatar-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "styleName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `styleName` | string | yes | A current DiceBear 10.x style name in lowercase, using hyphens for multiple words (for example, adventurer-neutral). |
| `seed` | string | no | Seed used to generate a deterministic avatar. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "options": {},
      "svg": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `options` | object | Resolved avatar options and style attributes. |
| `svg` | string | Generated avatar SVG markup. |

## Native endpoint

Through the native DiceBear API, this operation is `GET /:styleName/json` (base URL `https://api.dicebear.com/10.x`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-metadata.md) for the provider-specific parameters and requirements.

