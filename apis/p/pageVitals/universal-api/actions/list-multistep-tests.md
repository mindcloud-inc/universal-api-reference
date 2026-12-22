# PageVitals: List Multistep Tests



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-tests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-tests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/list-multistep-tests/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "cls": 1,
      "created": "string",
      "device": "string",
      "duration": 1,
      "id": "string",
      "inp": 1,
      "state": "string",
      "steps": [
        {}
      ],
      "successRate": 1,
      "successRates": [
        {}
      ],
      "tbt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `cls` | number |  |
| `created` | string |  |
| `device` | string |  |
| `duration` | number |  |
| `id` | string |  |
| `inp` | number |  |
| `state` | string |  |
| `steps` | array<object> |  |
| `successRate` | number |  |
| `successRates` | array<object> |  |
| `tbt` | number |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/multistep` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-multistep-tests.md) for the provider-specific parameters and requirements.

