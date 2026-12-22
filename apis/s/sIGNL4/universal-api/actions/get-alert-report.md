# SIGNL4: Get Alert Report

Retrieves an alert report from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-alert-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-alert-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/get-alert-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "acknowledged": 1,
        "categoryCounts": [
          {}
        ],
        "closed": 1,
        "start": "2026-05-07T12:00:00.000Z",
        "subscriptionId": "string",
        "teamId": "string",
        "type": 1,
        "typeString": "string",
        "unhandled": 1
      },
      "errors": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.acknowledged` | number |  |
| `data.categoryCounts` | array<object> |  |
| `data.closed` | number |  |
| `data.start` | date |  |
| `data.subscriptionId` | string |  |
| `data.teamId` | string |  |
| `data.type` | number |  |
| `data.typeString` | string |  |
| `data.unhandled` | number |  |
| `errors` | array<object> |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/alerts/report` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-alert-report.md) for the provider-specific parameters and requirements.

