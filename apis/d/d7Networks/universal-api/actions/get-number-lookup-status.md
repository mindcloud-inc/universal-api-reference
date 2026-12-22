# D7 Networks: Get Number Lookup Status

Retrieves number lookup status from D7 Networks.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-number-lookup-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-number-lookup-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-number-lookup-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Request ID returned by the D7 Number Lookup endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "network": "string",
      "ported": true,
      "reachable": true,
      "recipient": "string",
      "status": "string",
      "status_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `network` | string |  |
| `ported` | boolean |  |
| `reachable` | boolean |  |
| `recipient` | string |  |
| `status` | string |  |
| `status_code` | string |  |

## Native endpoint

Through the native D7 Networks API, this operation is `GET /hlr/v1/report/:requestId` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-number-lookup-status.md) for the provider-specific parameters and requirements.

