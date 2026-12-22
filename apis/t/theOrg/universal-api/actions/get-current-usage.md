# The Org: Get Current Usage

Retrieves current API usage from The Org.

```
POST https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/get-current-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a The Org `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/get-current-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOrg/actions/get-current-usage/run', {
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
        "additionalCredits": 1,
        "creditOverages": 1,
        "planCredits": 1,
        "planInterval": "string",
        "planResetDate": "string",
        "unlimited": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.additionalCredits` | number | Additional purchased credits |
| `data.creditOverages` | number | Current credit overages |
| `data.planCredits` | number | Included plan credits |
| `data.planInterval` | string | Billing interval for the current plan |
| `data.planResetDate` | string | Billing period reset date returned by The Org |
| `data.unlimited` | boolean | Whether the plan is unlimited |

## Native endpoint

Through the native The Org API, this operation is `GET /v1.1/usage` (base URL `https://api.theorg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-usage.md) for the provider-specific parameters and requirements.

