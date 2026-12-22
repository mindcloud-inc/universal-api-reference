# DiceBear: Generate Adventurer Neutral Avatar



```
POST https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/generate-adventurer-neutral-avatar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DiceBear `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/generate-adventurer-neutral-avatar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diceBear/actions/generate-adventurer-neutral-avatar/run', {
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
| `seed` | string | no | Seed value used to generate a deterministic avatar. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Byte array containing the generated SVG payload. |
| `type` | string | Buffer wrapper type returned by the MindCloud runner for binary-safe SVG output. |

## Native endpoint

Through the native DiceBear API, this operation is `GET /adventurer-neutral/svg` (base URL `https://api.dicebear.com/10.x`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-adventurer-neutral-avatar.md) for the provider-specific parameters and requirements.

