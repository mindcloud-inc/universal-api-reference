# Docmosis: Get Environment Summary



```
POST https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-environment-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docmosis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-environment-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docmosis/actions/get-environment-summary/run', {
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
      "accountEnvironmentSummary": {
        "accountEnvDetails": {
          "isActivated": true,
          "isDeleted": true,
          "isDisabled": true,
          "name": "Ava Chen"
        },
        "accountName": "Ava Chen",
        "pageQuota": {
          "isHardLimited": true,
          "pctUsed": 1,
          "pctUsedStr": "string",
          "quota": 1,
          "used": 1
        },
        "plan": {
          "name": "Ava Chen"
        },
        "ready": true
      },
      "shortMsg": "string",
      "succeeded": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountEnvironmentSummary.accountEnvDetails.isActivated` | boolean |  |
| `accountEnvironmentSummary.accountEnvDetails.isDeleted` | boolean |  |
| `accountEnvironmentSummary.accountEnvDetails.isDisabled` | boolean |  |
| `accountEnvironmentSummary.accountEnvDetails.name` | string |  |
| `accountEnvironmentSummary.accountName` | string |  |
| `accountEnvironmentSummary.pageQuota.isHardLimited` | boolean |  |
| `accountEnvironmentSummary.pageQuota.pctUsed` | number |  |
| `accountEnvironmentSummary.pageQuota.pctUsedStr` | string |  |
| `accountEnvironmentSummary.pageQuota.quota` | number |  |
| `accountEnvironmentSummary.pageQuota.used` | number |  |
| `accountEnvironmentSummary.plan.name` | string |  |
| `accountEnvironmentSummary.ready` | boolean |  |
| `shortMsg` | string |  |
| `succeeded` | boolean |  |

## Native endpoint

Through the native Docmosis API, this operation is `POST /environment/summary` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-environment-summary.md) for the provider-specific parameters and requirements.

