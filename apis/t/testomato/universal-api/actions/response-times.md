# Testomato: Response times

Retrieves project response times from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/response-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/response-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "start": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/response-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "start": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `start` | date | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentDownloadTime": 1,
      "dnsLookupTime": 1,
      "initialConnectionTime": 1,
      "requestTime": 1,
      "responseDate": "string",
      "sslTime": 1,
      "totalResponseTime": 1,
      "waitingTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentDownloadTime` | number |  |
| `dnsLookupTime` | number |  |
| `initialConnectionTime` | number |  |
| `requestTime` | number |  |
| `responseDate` | string |  |
| `sslTime` | number |  |
| `totalResponseTime` | number |  |
| `waitingTime` | number |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /project/:id/responseTimes` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/response-times.md) for the provider-specific parameters and requirements.

