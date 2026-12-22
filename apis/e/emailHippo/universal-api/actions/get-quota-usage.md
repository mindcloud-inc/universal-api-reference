# Email Hippo: Get Quota Usage

Retrieves quota usage details from Email Hippo.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/get-quota-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Email Hippo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/get-quota-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/get-quota-usage/run', {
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
      "accountId": 1,
      "errorSummary": "string",
      "licenseKey": "string",
      "nextQuotaResetDate": "string",
      "quotaRemaining": 1,
      "quotaUsed": 1,
      "reportedDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `errorSummary` | string |  |
| `licenseKey` | string |  |
| `nextQuotaResetDate` | string |  |
| `quotaRemaining` | number |  |
| `quotaUsed` | number |  |
| `reportedDate` | string |  |

## Native endpoint

Through the native Email Hippo API, this operation is `GET customer/reports/v3/quota/{{credentials.apiKey}}` (base URL `https://api.hippoapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quota-usage.md) for the provider-specific parameters and requirements.

