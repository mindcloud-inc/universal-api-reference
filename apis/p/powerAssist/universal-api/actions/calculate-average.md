# Power Assist: Calculate Average

Calculates an average with Power Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/calculate-average/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Power Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/calculate-average/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "numbers[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/calculate-average/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "numbers[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `numbers[]` | array<number> | yes | Array of numbers to average. Numeric strings are allowed when they do not contain formatting such as commas. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result` | number | Average value. |

## Native endpoint

Through the native Power Assist API, this operation is `POST /api/math/average` (base URL `https://power-assist.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-average.md) for the provider-specific parameters and requirements.

