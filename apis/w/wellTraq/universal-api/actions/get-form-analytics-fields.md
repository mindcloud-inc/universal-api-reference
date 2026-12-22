# WellTraq: Get Form Analytics Fields

Retrieves form analytics fields from WellTraq.

```
POST https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/get-form-analytics-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WellTraq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/get-form-analytics-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wellTraq/actions/get-form-analytics-fields/run', {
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
      "effectiveDate": "2026-05-07T12:00:00.000Z",
      "fieldName": "Ava Chen",
      "fieldValue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `effectiveDate` | date |  |
| `fieldName` | string |  |
| `fieldValue` | string |  |

## Native endpoint

Through the native WellTraq API, this operation is `GET /Forms/GetAnalyticsFields` (base URL `https://welltraq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-analytics-fields.md) for the provider-specific parameters and requirements.

