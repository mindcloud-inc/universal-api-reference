# Hamsa: Get Usage Statistics Numbers

Retrieves usage statistic totals from Hamsa.

```
POST https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hamsa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startPeriod": "string",
    "endPeriod": "string",
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hamsa/actions/get-usage-statistics-numbers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startPeriod": "string",
      "endPeriod": "string",
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startPeriod` | string | yes |  |
| `endPeriod` | string | yes |  |
| `projectId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "price": {
        "unit": "string",
        "value": 1
      },
      "requests": {
        "unit": "string",
        "value": "string"
      },
      "tokens": {
        "unit": "string",
        "value": 1
      },
      "transcription": {
        "unit": "string",
        "value": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `price.unit` | string |  |
| `price.value` | number |  |
| `requests.unit` | string |  |
| `requests.value` | string |  |
| `tokens.unit` | string |  |
| `tokens.value` | number |  |
| `transcription.unit` | string |  |
| `transcription.value` | number |  |

## Native endpoint

Through the native Hamsa API, this operation is `GET /v1/projects/statistics/numbers` (base URL `https://api.tryhamsa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-statistics-numbers.md) for the provider-specific parameters and requirements.

