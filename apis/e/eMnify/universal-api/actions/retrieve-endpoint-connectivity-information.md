# EMnify: Retrieve Endpoint Connectivity Information

Retrieves connectivity information for an endpoint from EMnify.

```
POST https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-connectivity-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EMnify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-connectivity-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "string",
    "endpointId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-connectivity-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authToken": "string",
      "endpointId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authToken` | string | yes | Auth token from Retrieve Authentication Token. |
| `endpointId` | number | yes | Endpoint ID to inspect. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriber` | boolean | no | Whether to request subscriber information in the connectivity lookup. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "replyTimestamp": "2026-05-07T12:00:00.000Z",
      "requestTimestamp": "2026-05-07T12:00:00.000Z",
      "subscriberInfo": {
        "error": "string",
        "success": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `replyTimestamp` | date |  |
| `requestTimestamp` | date |  |
| `subscriberInfo.error` | string |  |
| `subscriberInfo.success` | boolean |  |

## Native endpoint

Through the native EMnify API, this operation is `GET /endpoint/:endpoint_id/connectivity_info` (base URL `https://cdn.emnify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-endpoint-connectivity-information.md) for the provider-specific parameters and requirements.

