# DMSales: Get Refer Score Report ID

Retrieves a Refer Score report ID from DMSales.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/get-refer-score-report-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMSales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/get-refer-score-report-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/get-refer-score-report-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nip` | string | yes | Polish tax identification number for report lookup. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {},
      "details": "string",
      "exception_type": "string",
      "message": "string",
      "task_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data` | object |  |
| `details` | string |  |
| `exception_type` | string |  |
| `message` | string |  |
| `task_id` | string |  |

## Native endpoint

Through the native DMSales API, this operation is `GET /api/person/get-refer-score-report-id` (base URL `https://app.dmsales.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-refer-score-report-id.md) for the provider-specific parameters and requirements.

