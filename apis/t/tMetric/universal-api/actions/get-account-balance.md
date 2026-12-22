# TMetric: Get Account Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-account-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-account-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace identifier. |
| `userId` | number | no | Optional user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "month": {
        "actualSeconds": 1,
        "actualSecondsRounded": 1,
        "requiredSeconds": 1
      },
      "today": {
        "actualSeconds": 1,
        "actualSecondsRounded": 1,
        "requiredSeconds": 1
      },
      "week": {
        "actualSeconds": 1,
        "actualSecondsRounded": 1,
        "requiredSeconds": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `month.actualSeconds` | number |  |
| `month.actualSecondsRounded` | number |  |
| `month.requiredSeconds` | number |  |
| `today.actualSeconds` | number |  |
| `today.actualSecondsRounded` | number |  |
| `today.requiredSeconds` | number |  |
| `week.actualSeconds` | number |  |
| `week.actualSecondsRounded` | number |  |
| `week.requiredSeconds` | number |  |

## Native endpoint

Through the native TMetric API, this operation is `GET /accounts/:accountId/balance` (base URL `https://app.tmetric.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-balance.md) for the provider-specific parameters and requirements.

