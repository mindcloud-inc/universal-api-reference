# PickFu: Get Survey



```
POST https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PickFu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickFu/actions/get-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Survey GUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "id": "string",
      "name": "Ava Chen",
      "numResponses": 1,
      "questions": [
        {}
      ],
      "reporting": [
        "string"
      ],
      "sampleSize": 1,
      "status": "string",
      "surveyUrl": "https://example.com",
      "targeting": [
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
| `country` | string |  |
| `id` | string |  |
| `name` | string |  |
| `numResponses` | number |  |
| `questions` | array<object> |  |
| `reporting` | array<string> |  |
| `sampleSize` | number |  |
| `status` | string |  |
| `surveyUrl` | string |  |
| `targeting` | array<string> |  |

## Native endpoint

Through the native PickFu API, this operation is `GET /surveys/[:id]` (base URL `https://api.pickfu.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey.md) for the provider-specific parameters and requirements.

