# Click2Mail: Get Job Cost

Retrieves job cost details from Click2Mail.

```
POST https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/get-job-cost/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Click2Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/get-job-cost/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/get-job-cost/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | job id |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `details` | string | no | Returns the cost break down |
| `paymentType` | string | no | Default is Credit Card |
| `couponCode` | string | no | Coupon Code |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native Click2Mail API, this operation is `GET /molpro/jobs/{id}/cost` (base URL `https://stage-rest.click2mail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-cost.md) for the provider-specific parameters and requirements.

