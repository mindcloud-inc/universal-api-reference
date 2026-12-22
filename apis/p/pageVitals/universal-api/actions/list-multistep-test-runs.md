# PageVitals: List Multistep Test Runs



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-test-runs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-test-runs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "testId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-test-runs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "testId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes |  |
| `testId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bytesTotal": 1,
      "cls": 1,
      "cpuTotal": 1,
      "created": "string",
      "device": "string",
      "duration": 1,
      "id": "string",
      "inp": 1,
      "status": "string",
      "tbt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytesTotal` | number |  |
| `cls` | number |  |
| `cpuTotal` | number |  |
| `created` | string |  |
| `device` | string |  |
| `duration` | number |  |
| `id` | string |  |
| `inp` | number |  |
| `status` | string |  |
| `tbt` | number |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/multistep/:testId/runs` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-multistep-test-runs.md) for the provider-specific parameters and requirements.

