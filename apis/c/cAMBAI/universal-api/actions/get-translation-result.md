# CAMB.AI: Get Translation Result

Retrieves a translation result from CAMB.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translation-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CAMB.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translation-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "run_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cAMBAI/actions/get-translation-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "run_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `run_id` | number | yes | Run identifier returned by a completed translation task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "texts": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `texts` | array<string> | Translated text segments in the same order as the input. |

## Native endpoint

Through the native CAMB.AI API, this operation is `GET /translation-result/:run_id` (base URL `https://client.camb.ai/apis`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-translation-result.md) for the provider-specific parameters and requirements.

