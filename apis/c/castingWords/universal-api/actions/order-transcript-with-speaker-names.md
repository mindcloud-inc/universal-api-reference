# CastingWords: Order Transcript With Speaker Names

Creates a transcript order with speaker names in CastingWords.

```
POST https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/order-transcript-with-speaker-names/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CastingWords `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/order-transcript-with-speaker-names/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "names[]": [
      "Ava Chen"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/order-transcript-with-speaker-names/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "names[]": ["Ava Chen"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Public audio or video URL to transcribe. |
| `names[]` | array<string> | yes | Known speaker names for the transcript. Accepts multiple values as an array. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `test` | string | no | Set to 1 to run a CastingWords test order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audiofiles": [
        1
      ],
      "message": "string",
      "order": "string",
      "test_message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audiofiles` | array<number> | Created or simulated audiofile IDs. |
| `message` | string | CastingWords order result message. |
| `order` | string | CastingWords order identifier. |
| `test_message` | string | Provider test-mode note when present. |

## Native endpoint

Through the native CastingWords API, this operation is `POST order_url` (base URL `https://castingwords.com/store/API4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/order-transcript-with-speaker-names.md) for the provider-specific parameters and requirements.

